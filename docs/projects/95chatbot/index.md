# Collaborative AI Chatbot

An AI chatbot that reads a GroupMe chat for ambulance crew schedule changes and updates the shared Google Sheets coverage calendar for a collaborative of five volunteer rescue squads.

## The problem

"The Collaborative" (radio name *Station 95*) is five neighboring EMS squads that pool crews to cover nights and weekends for 911 service. Members announce staffing changes in a GroupMe chat, mixed in with unrelated chatter ("54 won't have a crew Wednesday 2200–0100"). One administrator reads the chat and edits the calendar by hand. When that lags or goes wrong, the calendar stops matching real coverage.

## The approach

The bot replaces the manual read-and-transcribe step:

1. Read new GroupMe messages and decide which ones are schedule changes and which are noise.
2. Work out who is asking and what they mean (squad, dates, times, add/remove/swap), using a deterministic first pass, then a cheap model, then a stronger model only when needed.
3. Check the calendar, then apply the change through a calendar service.
4. Confirm in the chat, or ask a clarifying question when unsure.

The administrator can always override or undo. See the [scoping document](https://github.com/intellectcubed/CollaborativeAIChatbot/blob/main/docs/ideation/Scoping.md) for the full design, risks, and 3-week plan.

## Privacy

Real 911 call details (patient names, addresses, ages, medical conditions) must never reach an LLM or be stored. Chat text is redacted locally before any model call, and real chat exports are never committed (`data/` is git-ignored).

## More

- [Overview](overview.md): architecture, how a message is processed, evals
- [Components](components.md): the services and the message pipeline
