# Components

The chatbot runs as a few small services in Docker. A GroupMe message comes in through a webhook. It is cleaned of personal information and placed on a queue. An agent then works through it one stage at a time. Every step is recorded so that any decision can be reviewed later.

<!-- Diagram goes here, e.g. ![How a message is processed](images/high-level-chatbot.svg) -->

## Services

| Component | What it does |
|---|---|
| **Ingest** (FastAPI) | Receives the GroupMe webhook and checks the shared token. Runs the PII filter, starts a trace and puts the message on the queue. Messages from the admin group (a numbered choice, a command, or YES) are routed as admin turns. |
| **PII filter** | Local and deterministic, with no model calls. Removes sentences that read like 911 call details and redacts phone numbers, addresses and names. If it isn't sure a message is clean, it fails closed. Raw text never leaves ingest. |
| **Queue** (ElasticMQ, SQS-compatible) | Decouples ingest from the agent. A message that fails with a transient error, such as a model or calendar outage, is redelivered. A message that keeps failing goes to a dead-letter queue. |
| **Agent** | A worker that takes messages from the queue and runs them through the pipeline below. Only the agent holds the model API key. |
| **LLM manager** | Each step's model, effort and token limit come from `llm.toml`. It sends calls to Anthropic or OpenRouter and enforces a spending limit per message and per day, with a kill switch. |
| **Calendar service** | The Google Sheets coverage calendar, reached over HTTP. The bot reads each day's schedule and can preview or apply *NoCrew* and *AddCrew* changes. |
| **Trace store** (Postgres) | Records every step, model call, token count, cost and outgoing reply. Message text can only be stored once it has been redacted. |
| **Replay workbench** | A web tool that replays messages as a chosen member at a chosen time. It also edits prompts and scores them against labelled examples. |
| **Channels** | Where replies go: the squad group chat, the admin group, or a log only. |

## The pipeline

Each message goes through these stages in order. Any stage can end the run early, for example when a message is noise or a duplicate.

1. **Dedupe**: skips a message that has already been processed.
2. **Chat history**: loads recent chat as context. That's the last hour from every squad, plus a few earlier lines from the sender's squad within 48 hours.
3. **Intent check** (small model): a cheap yes/no on whether this is a schedule change. Only a confident "no" stops the message. The model also picks out date words such as "Wednesday" or "tonight".
4. **Date resolution** (code): turns those words into real calendar dates. A message sent between midnight and 6 AM refers to the shift already in progress.
5. **Schedule lookup** (calendar): fetches the calendar for those dates. If a squad gives up a shift it isn't scheduled for, the bot asks which day they meant.
6. **Interpret** (model): one structured call that turns the message into commands. If confidence is below 0.9, it tries once more with a stronger model.
7. **Validate** (code): checks every command against the calendar. Is the shift time real? Is the squad actually scheduled? Is it the sender's own squad?
8. **Gate** (policy): at 0.9 or above, the change is applied. From 0.5 up to 0.9, the sender is asked to confirm. Below 0.5, the admin is flagged.
9. **Resolve ambiguity** (model): when the bot is unsure, it posts numbered options to the admin group. The admin replies with a number.
10. **Apply** (calendar): makes all the changes, or none of them. In dry-run mode it only previews them.
11. **Respond**: sends questions and refusals, and results if the policy says to announce them. Each reply is saved to an outbox first, so it is never sent twice.

## Safety rails

- **Code decides the facts.** Models read language. Plain code handles dates, shift windows and calendar checks.
- **Writes need two switches.** The policy must be set to `live`, and `CALENDAR_ALLOW_WRITES=1` must be set on the agent.
- **The admin stays in charge.** Low-confidence messages go to a person, and the admin can override or undo any change.
- **A weekly report** counts admin questions, overrides and model spend. It contains no message text.
