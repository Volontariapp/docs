# Post-processors

This folder gathers design notes and open decisions about the post-processors (Redis Streams consumers) and how they are fed by the `event_queue` outbox. The documents are in French.

## Navigation

| # | Document | Content |
| :--- | :--- | :--- |
| 01 | [Stream fan-out (`user.deleted`)](01-fan-out-streams-user-deleted.md) | Why one event is copied into N streams, comparison with 1 stream and N consumer groups, DLQ, open decision. |

## See also

- [C3 - Async Patterns & Flows](../architecture/C3-Async-Patterns-And-Flows.md) for the transactional outbox and Redis Streams.
