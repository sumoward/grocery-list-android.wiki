# Grocery List (Android) — Wiki

Welcome to the documentation Wiki for **Grocery List for Android**, a lightweight, offline-first family shopping list built with **Kotlin + Jetpack Compose**, **Room**, and **WorkManager**.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — small, free tools that do one job well with no ads, no tracking, and no mandatory accounts.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Prerequisites (JDK 17, Android SDK 35), Gradle commands, ADB install, and CI checks
- **[Architecture](Architecture)** — Package layout (`data/`, `domain/`, `ui/`, `work/`), Room database, and Mermaid data flow
- **[Usage and FAQ](Usage-and-FAQ)** — Repeating items, "What am I forgetting?", WhatsApp sharing/import, Irish supermarket links, and roadmap

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Pure-Kotlin domain separation, WorkManager recurrence testing, and server-free WhatsApp sharing

## What Was Explored Here

- Clean separation between pure Kotlin domain logic (`domain/`) and Android Room/Compose layers so core rules stay fast to unit test on the JVM
- Background recurrence scheduling with `WorkManager` (`RecurrenceWorker`)
- Bidirectional WhatsApp sharing via Android `ACTION_SEND` intents without needing an external server
- Iterative development and testing in interplay with coding agents