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

### 8. 4 Bakery Color Themes with 3-Color Swatch Previews
- 🍫 **Artisan Cocoa** (Classic Warm Bakery Cocoa & Caramel - Default)
- 🍓 **Strawberry Shortcake** (Rose Pink & Berry Cream)
- 👑 **Royal Red Velvet** (Deep Red Velvet Cocoa & Cream Cheese)
- 🌙 **Midnight Truffle** (Gold Amber & Dark Truffle Mode)

---

## 🛠️ Tech Stack & Architecture

- **Language**: Kotlin 2.2
- **UI Framework**: Jetpack Compose with Material 3 & Navigation Compose
- **Database & Security**: SQLCipher 4.6.1 / SQLite / Room schema v5 with hardware MasterKey (`EncryptedSharedPreferences`)
- **Architecture**: Clean MVVM with Unidirectional Data Flow (`StateFlow` & Coroutines)
- **Unit Testing**: JUnit 4, Kotlin Coroutines Test, custom-category mapping, quantity/weight pricing, backup/restore, reports, security, and SQL/CSV injection prevention.

---

## 🧪 Testing Summary

Ovenly Bytes includes comprehensive Unit, Integration, and Security Test coverage:
- **Run Tests Command**: `./gradlew testDebugUnitTest`
- **Current Unit Test Suite**: 33 tests, 100% green (`33 passed, 0 skipped, 0 failed`)
- **Full Verification**: `./gradlew testDebugUnitTest lintDebug assembleDebug`

---

## 📱 How to Run in Android Studio

1. Open **Android Studio** (Ladybug / Koala / Hedgehog or newer).
2. Open the root project directory (`OvenlyBytes`).
3. Allow Gradle to sync dependencies.
4. Select an Android Emulator or connected device (Android 7.0 / API 24+).
5. Click **Run (▶)**!
