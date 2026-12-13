# AI & Agent Lessons Learned (Grocery List for Android)

This page records what we learned about working with AI and autonomous coding agents while building **Grocery List for Android** (`sumoward/grocery-list-android`).

## How AI & Agents Interacted with Kotlin, Room & WorkManager

- **Pure Kotlin `domain/` layer maximizes agent velocity:** Keeping list rules, recurring-item logic, and "What am I forgetting?" heuristics free of Android framework imports let agents run fast JVM unit tests on every change without waiting for emulator boots.
- **Server-free sharing via `ACTION_SEND` avoids backend sprawl:** Designing bidirectional WhatsApp text sharing/import gave families a practical sync workflow with zero accounts, zero servers, and zero ongoing hosting cost.
- **Explicit package boundaries (`data/`, `domain/`, `ui/`, `work/`):** Clear layering kept Room DAOs, Compose screens, and `RecurrenceWorker` decoupled so agents rarely broke unrelated layers.

## Verification Boundaries

- **JVM domain tests + Gradle lint vs. Room migrations & real sharing intents:** Business logic and Compose builds verify cleanly in CI, while Room schema upgrades and real WhatsApp `ACTION_SEND` handoffs require emulator or phone testing.

## Practical Takeaways

- **Keep domain logic Android-free:** Every rule you keep in pure Kotlin is 10x faster for both humans and agents to test.
- **Start with OS intents before building a sync backend:** Structured text import/export over WhatsApp or Share sheets solves real family workflows with zero infrastructure.
- **Test recurrence boundary dates:** Midnight rollovers, weekly intervals, and timezone changes are classic places where unit tests catch silent bugs.
