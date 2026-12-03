# EMS Scheduling Chatbot: Overview

An AI assistant for a volunteer EMS collaborative. It reads a busy group chat, recognizes when a crew is giving up or picking up a shift, and updates the shared coverage calendar. Anything it isn't sure about goes to a person.

## The problem

Five neighboring rescue squads share overnight and weekend 911 coverage. Members post schedule changes in a GroupMe chat, for example "54 won't have a crew Wednesday 2200–0100". These posts are mixed in with everyday conversation. One volunteer administrator used to read the chat and update the calendar by hand. When that work fell behind, the calendar no longer matched who was actually on duty.

The chat also mentions real 911 calls, so it can contain patient names, addresses and medical details. None of that may ever reach a language model.

## Architecture

![How a message is processed](images/architecture.svg){ style="display: block; width: 100%; max-width: 860px; margin: 1rem auto;" }

The core is a **deterministic workflow with LLM steps at fixed points**, rather than a free-roaming agent. That keeps it predictable, testable and cheap. The guiding rule is: ***the model reads the language; code decides the facts.***

1. **Privacy first.** A local, rule-based PII filter redacts patient details and member names before a message is queued, stored or sent to a model. If it can't be sure a message is clean, it holds the message back (*fail closed*).
2. **Tiered model routing.**
    - A small, cheap model decides whether the message is a schedule change at all.
    - The same model turns the message into structured commands (JSON validated against a schema).
    - If its confidence is low, the message goes once to a stronger model.
3. **Grounding in real data.** The model only reports date words such as "Wednesday" or "tonight". Plain code turns them into calendar dates and fetches that day's schedule, which the model then sees. The prompt also includes the recent chat history, trimmed to fit.
4. **Validation in code.** Before anything changes, code checks every proposed command:
    - Is it a real shift time?
    - Is the squad actually on the calendar?
    - Is the sender changing their own squad's shift?
5. **Confidence gating with a human in the loop.**
    - High confidence: the change is applied.
    - Medium confidence: the sender is asked to confirm.
    - Low confidence: the admin receives numbered options and replies with a number.
6. **Safe writes.** Changes go through the calendar service's API and are applied all together or not at all. A dry-run mode previews them without writing anything, and writing needs two separate switches turned on.

## Observability and evaluation

- **End-to-end tracing.** Every step of every message is stored in Postgres, keyed by a trace ID. That includes inputs, outputs, model, token count, cost and decision, so any outcome can be explained afterward.
- **Replay workbench.** It replays a message as any member at any point in time. It also edits prompts live and scores them against a labeled ("golden") dataset drawn from real, redacted chat history. Old and new prompts are compared side by side before a change goes in.
- **Simulated users.** A second model plays squad members working toward a goal. An LLM-as-judge decides on its checks *before* the run, then gives a verdict for each one with the evidence.
- **Cost controls.** Each message and each day has a spending limit, and a kill switch stops all model calls.

## What's next

- **A self-healing loop.** An offline agent reviews the traces and the admin's corrections, proposes prompt or code fixes as a pull request, and runs them against the eval suite. A person reviews, merges and deploys. The agent may never weaken the privacy filter or the safety policy.

## Tech stack

Python · FastAPI · Anthropic Claude (Haiku / Sonnet) · OpenRouter · Postgres · SQS (ElasticMQ) · Docker · GroupMe API · Google Sheets calendar service

[Component details →](components.md)
