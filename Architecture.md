# Architecture

Grocery List follows a clean unidirectional MVVM architecture with a pure-Kotlin `domain` package decoupled from Android framework dependencies.

## Data Flow

```mermaid
flowchart TD
    UI["Jetpack Compose UI (GroceryApp.kt)"] -->|User events| VM["GroceryViewModel"]
    VM -->|Read / Write| REPO["GroceryRepository"]
    REPO --> DAO["Room GroceryDao"]
    DAO --> DB["SQLite (GroceryDatabase)"]
    VM --> DOM["Pure Domain Logic (Categories, ListSections, Recurrence, ShareFormatter, Staples, Stores)"]
    WM["WorkManager (RecurrenceWorker, every 12h)"] --> REPO
    SHARE["WhatsApp / Android Share Intent (ACTION_SEND)"] --> MAIN["MainActivity"]
    MAIN --> VM
```

## Package Breakdown (`com.sumoward.grocerylist`)

| Package / File | Responsibility |
| --- | --- |
| `GroceryApplication.kt`, `MainActivity.kt` | App initialization, `singleTop` launcher, and `ACTION_SEND` (`text/plain`) import handling |
| `data/Entities.kt`, `GroceryDao.kt`, `GroceryDatabase.kt`, `GroceryRepository.kt` | Local Room persistence (`room-ktx 2.6.1`) and repository abstraction (designed to allow future Firestore sync) |
| `domain/Categories.kt`, `ListSections.kt` | Supermarket aisle categorization and list section sorting |
| `domain/Recurrence.kt`, `Staples.kt` | Repeating item schedules (weekly, fortnightly, 4-weekly, custom N days) and household staples / "Probably running low" heuristics |
| `domain/ShareFormatter.kt`, `Stores.kt` | WhatsApp text formatting/parsing and deep-link builders for Irish supermarkets |
| `ui/GroceryApp.kt`, `GroceryViewModel.kt`, `Sharing.kt` | Material 3 Jetpack Compose screens, reactive state, and share-sheet helpers |
| `work/RecurrenceWorker.kt` | Periodic `WorkManager` job checking overdue repeating items every 12 hours |

## Unit Test Coverage

Pure domain logic is verified with JUnit 4 tests in `app/src/test/java/com/sumoward/grocerylist/domain/`:
- `CategoriesTest.kt`
- `ListSectionsTest.kt`
- `RecurrenceTest.kt`
- `ShareFormatterTest.kt`