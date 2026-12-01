# Ovenly Bytes - Standalone Android POS & Bakery Management App 🧁🎂

> **"Freshly Baked With Love ❤️ • 100% Eggless"**  
> A modern, offline-first, hardware-encrypted Android bakery POS & management app built with **Kotlin**, **Jetpack Compose (Material 3)**, **SQLCipher**, and **SQLite (Room Database)**.

[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)]()

---

## 🚀 Key Features

### 1. Hardware-Encrypted Security & Android 15/16 16 KB Compliance
- **256-Bit AES SQLCipher Database**: Entire SQLite database (`ovenly_bites_database.db`) is encrypted at rest on disk.
- **Android Keystore & EncryptedSharedPreferences**: Shop profile settings, phone numbers, and keys are encrypted using hardware-backed Master Keys (`MasterKey`).
- **Legacy Database Key Support**: Existing encrypted databases continue to open with their original passphrase; unreadable database files are preserved for recovery instead of being silently deleted.
- **Android 15/16 16 KB Page Alignment**: Native C++ shared libraries (`libsqlcipher.so` 4.6.1) aligned for 16 KB memory page size hardware requirements.
- **Zero Cloud Leakage**: 100% offline-first architecture—customer contacts, orders, and sales data never leave the phone.

### 2. Delivery Policy & Same-Day Express Delivery Option
- **Explicit Booking & Delivery Date Display**: Every order card displays both **Booking Date** and **Delivery Date** clearly (e.g. `Booked: 24 Oct 2024 • Deliv: 26 Oct 2024 (5:00 PM)`).
- **1-Day Advance Notice Policy**: Standard minimum delivery date requires at least 1 day advance notice.
- **⚡ Same-Day Express Delivery Toggle**: Toggle switch (`⚡ Allow Same-Day Express Delivery`) enables today's delivery date for urgent same-day orders.

### 3. WhatsApp & Phone Call Order Tracking
- **Channel Indicators**: Distinct color badges (🟢 **WhatsApp**, 🔵 **Phone Call**, 🟣 **Walk-in**).
- **One-Tap WhatsApp Receipt Generator**: Formats itemized order summaries with weights, piped cake message, advance paid, and balance due.
- **Automated Customer Updates**:
  - *Order Confirmation & Invoice*
  - *Baking Progress Notice* ("Your cake is baking with love in our oven!")
  - *Ready for Pickup / Out for Delivery Alert*
  - *Payment Received & Thank You Alert*
- **Native Phone Dialer**: Instant call to customer from order card or customer directory.

### 4. Order Sorting & Advanced Filtering
- **Multi-Option Order Sorting**: Sort orders by **Delivery Date**, **Order ID**, **Total Amount**, or **Balance Due**.
- **Status Filters**: Quick filtering by *All*, *Received*, *Baking*, *Ready*, *Delivered*, and *Cancelled*.

### 5. Per-Item Quantity & Weight Selling with Custom Pricing
- **Per-Item Sale Mode**: Each menu item can be sold **By Weight** or **By Quantity**; existing items default to **By Weight** for backward compatibility.
- **By Weight**: Presets for 250 g, 500 g, ½ KG, 1 KG, 1.5 KG, and 2 KG, plus unlimited custom portions and prices.
- **By Quantity**: Presets for 1 pc, 2 pcs, 6 pcs, and 12 pcs, plus custom quantities, packs, boxes, and prices.
- **Flexible Order Pricing**: Uses exact configured variant prices where available, estimates unconfigured weights from configured portions, and supports on-the-fly custom overrides and ad-hoc items.
- **Seasonal Rate Handling**: Seasonal items prompt for a per-order market price instead of silently using a stored default.
- **Custom Menu Categories**: Create categories such as Cupcakes or Muffins from **Menu ➔ New Category**, assign them while adding/editing items, and use them in order filters, ad-hoc order items, and category revenue reports.

### 6. Advanced Financial Reports & Revenue Analytics
- **Primary KPIs**: Total Orders, Total Revenue, Total Pending Balance Due.
- **Advanced Metrics**: **Average Order Value (AOV)** and **Payment Collection Rate (%)**.
- **Sales by Bakery Category**: Visual breakdown displaying revenue share across *Classic Cakes*, *Premium Collection*, *Brownies*, *Cookies*, etc.
- **Time Comparison & Trends**: Compare Today, This Month, and This Year with daily, monthly, and annual sales progress bars.

### 7. Multi-Format Database Backup & Intelligent Restore (SQL / CSV)
- **SQL Script Dump (.sql)**: Exports complete database as standard SQL `INSERT INTO` statements.
- **CSV Spreadsheet (.csv)**: Exports records into multi-section CSV files compatible with Excel & Google Sheets.
- **Complete Data Fidelity**: New backups preserve custom menu categories, sale type, custom variants, third size/price, discounts, message templates, and created timestamps across all formats.
- **Intelligent Auto-Format Detection**: Sniffs the first 1 KB of file header content to detect `.sql` or `.csv` formats automatically during restore.
- **Safer Restore**: Empty backups are rejected and database replacement runs in a single transaction, preventing partially restored or wiped data. Older backups remain supported and default missing sale modes to **By Weight**.

### 8. 10 Bakery Color Themes with 3-Color Swatch Previews
- 🍫 **Artisan Cocoa** (Classic Warm Bakery Cocoa & Caramel - Default, Free)
- ☀️ **Vanilla Morning** (Bright Vanilla White & Honey Glow - Free)
- 🍓 **Strawberry Shortcake** (Rose Pink & Berry Cream - Pro)
- 👑 **Royal Red Velvet** (Deep Red Velvet Cocoa & Cream Cheese - Pro)
- 🌿 **Pistachio Mint** (Fresh Pistachio Green & Cream - Pro)
- 🌙 **Midnight Truffle** (Gold Amber & Dark Truffle Mode - Pro)
- 🍋 **Lemon Meringue** (Light Lemon Cream & Honey - Light, Pro) *(New in 1.0.16)*
- 🫐 **Blueberry Cream** (Light Sky Blue & Fresh Cream - Light, Pro) *(New in 1.0.16)*
- 💜 **Lavender Macaron** (Light Lavender & Violet Sugar - Light, Pro) *(New in 1.0.16)*
- 🍑 **Peach Sorbet** (Light Peach & Apricot Glaze - Light, Pro) *(New in 1.0.16)*

The four light themes use a pale pastel header with dark text, while buttons and accents keep a deeper shade so they stay readable. Since 1.0.16 every screen (Orders, Order Details, New Order, Settings, Menu, Reports, Customers, Expenses) follows the selected theme.

### 9. Scheduled Auto-Backup & Delivery Reminders (New in 1.0.15)
- **⏰ Daily Automatic Backup (Pro)**: A background WorkManager job writes a dated `.sql`/`.csv` backup into a folder you choose (via the Storage Access Framework, permission persisted). Point it at a synced Drive/Dropbox folder for an off-device copy — closing the lost-phone data-loss gap.
- **🔔 Delivery-Day Reminders (Free)**: An opt-in morning notification lists the orders due for delivery that day, with slots and balance to collect. Local-only; no network, no push server.

### 10. PDF Invoices, Expenses & Profit, App Lock (New in 1.0.15)
- **🧾 PDF Invoice — Share or Print (Pro)**: Generate a printable A4 tax invoice from any order (shop header, itemized table, totals, optional GST breakdown) and share it via WhatsApp/email or send it to the Android print framework ("Save as PDF" included).
- **💸 Expense Tracking & Net Profit (Pro)**: Log costs (ingredients, packaging, rent, transport, …) in a dedicated Expenses screen. Reports now shows **Net Profit = Revenue − Expenses** for the selected period.
- **🔐 App Lock (Pro)**: Require fingerprint / face / device PIN (BiometricPrompt) to open the app, so the already-encrypted data is also shielded from whoever picks up an unlocked phone.

### 11. Configurable Currency & GST Breakdown (New in 1.0.15, Free)
- **Currency Symbol**: Replace the default ₹ with any symbol ($, €, ₨, …) in Settings — applies to cards, receipts and invoices.
- **GST on Receipts & Invoices**: Toggle a GST-inclusive tax split (CGST/SGST) at a configurable rate. Prices stay GST-inclusive, so stored totals and reports are unchanged — only the printed breakdown is added.

### 12. Google Play Feedback Prompt (New in 1.0.17, Play build only)
- **⭐ Monthly In-App Review**: Uses the Google Play In-App Review API to ask for a rating without leaving the app. It never asks in the first 3 days after install, asks **at most once every 30 days**, and each app open has only a 25% chance of asking once eligible, so the timing is random. Shown on the Dashboard about 2.5 s after opening (after App Lock is cleared). Google Play also enforces its own quota and may skip showing it.
- **Rate us row**: Settings → About → *Rate us on Google Play* opens the store listing at any time.
- Disabled in the `personal` flavor (not distributed on Play). Logic lives in `util/ReviewPrompter.kt`.

---

## 🛠️ Tech Stack & Architecture

- **Language**: Kotlin 2.4 (Kotlin 2.4.21, AGP 9.5.3, compileSdk 37, targetSdk 37)
- **Large-screen ready**: resizable single-activity that fills foldables/tablets with no letterboxing and preserves state across rotation/fold/resize (Google Play adaptive Tier 3 baseline)
- **UI Framework**: Jetpack Compose with Material 3 & Navigation Compose
- **Database & Security**: SQLCipher 4.20.0 / SQLite / Room schema v7 with hardware MasterKey (`EncryptedSharedPreferences`); app lock via AndroidX BiometricPrompt
- **Background Work**: WorkManager 2.12 (daily auto-backup + delivery-day notifications)
- **Play Services**: Play Billing 8 (one-time Pro unlock) and Play In-App Review 2.0.2 (monthly feedback prompt)
- **Documents**: Native `PdfDocument` invoices shared via `FileProvider` and the Android print framework
- **Architecture**: Clean MVVM with Unidirectional Data Flow (`StateFlow` & Coroutines)
- **Catalog & Seeding**: Master bakery catalog pre-loaded on first run (clean transaction slate with zero demo customers or dummy orders)
- **Unit Testing**: JUnit 4, Kotlin Coroutines Test, custom-category mapping, quantity/weight pricing, backup/restore, reports, security, and SQL/CSV injection prevention.

---

## 🧪 Testing Summary

Ovenly Bytes includes comprehensive Unit, Integration, and Security Test coverage:
- **Run Tests Command**: `./gradlew testPersonalDebugUnitTest`
- **Current Unit Test Suite**: 139 tests per variant, 100% green (`139 passed, 0 skipped, 0 failed`)
- **Full Verification**: `./gradlew testPersonalDebugUnitTest testStoreDebugUnitTest assemblePersonalDebug assembleStoreDebug`

---

## 📱 How to Run in Android Studio

1. Open **Android Studio** (Ladybug / Koala / Hedgehog or newer).
2. Open the root project directory (`OvenlyBytes`).
3. Allow Gradle to sync dependencies.
4. Select an Android Emulator or connected device (Android 7.0 / API 24+).
5. Click **Run (▶)**!
