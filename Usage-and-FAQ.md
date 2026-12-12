# Usage and FAQ

## Core Workflows

- **Daily shopping:** Add items (automatically grouped by supermarket aisle), check them off into the basket as you shop, and tap **Done shopping** to record purchase history.
- **Repeating items:** Configure an item to repeat weekly, fortnightly, every 4 weeks, or every *N* days. Items automatically return to the list once the interval elapses since the last purchase (checked on app launch and every 12 hours via `WorkManager`).
- **"Forgetting?" checklist:** Review common household staples and **Probably running low** suggestions derived from your own buying cadence.
- **WhatsApp two-way sharing:** Tap share to send a cleanly formatted list to a family chat. When someone sends you a list on WhatsApp, select **Share → Grocery List** to parse and import those items directly.
- **Irish supermarket search links:** Each item's menu opens a search directly on **Tesco**, **Dunnes Stores**, **SuperValu**, or **Lidl**.

## FAQ

**Why do supermarket links open the browser instead of showing live prices?**  
Irish supermarkets do not provide public product/price APIs, so the app uses clean HTTPS deep links (`ACTION_VIEW`) instead of fragile scraping or third-party servers.

**Does the app collect or upload my shopping list?**  
No. All data stays locally in Room SQLite on your device. No analytics, ads, or accounts are used.

**What's on the roadmap?**
- Optional real-time sync between family phones (Firebase Firestore behind `GroceryRepository`)
- Reminder notifications when repeating items automatically return to the list