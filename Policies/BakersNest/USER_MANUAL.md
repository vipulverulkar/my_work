# BakersNest — Complete Installation, Setup & User Manual

Welcome to **BakersNest**, the ultimate offline-first Point of Sale (POS) and Order Management System designed specifically for home bakers, cake artists, and commercial pastry shops!

---

## Table of Contents
1. [System Requirements](#1-system-requirements)
2. [Installation Guide](#2-installation-guide)
   - [Method A: Installing from Google Play Store](#method-a-installing-from-google-play-store)
   - [Method B: Manual APK Installation](#method-b-manual-apk-installation)
   - [Method C: Building from Source (Developers)](#method-c-building-from-source-developers)
3. [Initial Setup & First-Run Configuration](#3-initial-setup--first-run-configuration)
   - [Step 1: Selecting your Bakery Theme](#step-1-selecting-your-bakery-theme)
   - [Step 2: Configuring Shop Details](#step-2-configuring-shop-details)
   - [Step 3: Setting Up Menu Catalog & Categories](#step-3-setting-up-menu-catalog--categories)
4. [Daily Bakery Operations Guide](#4-daily-bakery-operations-guide)
   - [Taking Walk-in & Custom Cake Orders](#taking-walk-in--custom-cake-orders)
   - [Order Lifecycle Tracking](#order-lifecycle-tracking)
   - [Sending Instant WhatsApp Receipts](#sending-instant-whatsapp-receipts)
   - [Viewing Financial Reports & Sales Ledgers](#viewing-financial-reports--sales-ledgers)
5. [Data Backup, Security & Restore](#5-data-backup-security--restore)
   - [Database Encryption Security](#database-encryption-security)
   - [Creating Local Backups](#creating-local-backups)
   - [Restoring Data on a New Device](#restoring-data-on-a-new-device)
6. [Troubleshooting & FAQs](#6-troubleshooting--faqs)

---

## 1. System Requirements

| Specification | Minimum Requirement | Recommended |
|---|---|---|
| **Operating System** | Android 7.0 (API 24 - Nougat) or higher | Android 12.0+ (API 31+) |
| **RAM** | 2 GB | 4 GB+ |
| **Free Storage Space**| 50 MB | 200 MB (for local backups & photos) |
| **Display Resolution**| 720 x 1280 (Phone) | 1080 x 1920+ (Phone / 7" & 10" Tablets) |
| **Connectivity** | **None (100% Offline)** | Internet optional (for WhatsApp sharing) |

---

## 2. Installation Guide

### Method A: Installing from Google Play Store
1. Open the **Google Play Store** on your Android phone or tablet.
2. Search for **BakersNest**.
3. Tap **Install**. Once downloaded, launch **BakersNest** from your app drawer.

---

### Method B: Manual APK Installation
If installing via an APK file directly:
1. Transfer the `BakersNestIndia-v1.0.11.apk` file to your Android device.
2. Open your device's **Files / File Manager** app and tap the APK file.
3. If prompted, grant permission to *"Install apps from unknown sources"* for your file manager.
4. Tap **Install** and launch the app upon completion.

---

### Method C: Building from Source (Developers / Custom Builds)
To compile and build OvenlyBytes from source code:

#### Prerequisites:
* **Android Studio**: Ladybug (2024.2.1) or newer.
* **JDK**: OpenJDK 17.
* **Android SDK**: API Level 35 (Android 15).

#### Build Steps:
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-repo/OvenlyBytes.git
   cd OvenlyBytes
   ```
2. **Open Project in Android Studio**:
   Launch Android Studio -> `File` -> `Open` -> Select the `OvenlyBytes` folder.
3. **Gradle Sync**:
   Allow Gradle to download dependencies and sync automatically.
4. **Build & Install APK**:
   Connect your Android device via USB (with USB Debugging enabled) and run:
   ```bash
   ./gradlew installDebug
   ```
   Or click **Run 'app'** (`Shift + F10`) inside Android Studio.

---

## 3. Initial Setup & First-Run Configuration

When launching BakersNest for the first time, take a few minutes to customize your storefront:

### Step 1: Selecting your Bakery Theme
1. Navigate to **Settings** (⚙️ icon in the top right corner).
2. Tap **App Theme**.
3. Choose from **4 Artisanal Bakery Themes**:
   - 🍫 *Artisan Cocoa* (Classic Warm Bakery)
   - 🍓 *Strawberry Shortcake* (Rose & Cream)
   - 🎂 *Royal Red Velvet* (Deep Burgundy)
   - 🌙 *Midnight Truffle* (Sleek Dark Mode)

### Step 2: Configuring Shop Details
1. Under **Settings** -> **Shop Profile**:
   - **Shop Name**: Enter your bakery title (e.g., *Sweet Treats Bakery*).
   - **Tagline**: E.g., *Freshly Baked With Love ❤️*.
   - **Currency**: Prices are shown in Indian Rupees (₹); other currencies are not supported yet.
   - **Contact Phone / WhatsApp**: Primary business contact number for invoices.

### Step 3: Setting Up Menu Catalog & Categories
1. Tap the **Menu Catalog** tab.
2. Tap **+ Add Category** to create categories like:
   - *Custom Cakes*
   - *Cupcakes & Muffins*
   - *Pastries & Tarts*
   - *Breads & Buns*
   - *Beverages*
3. Inside each category, tap **+ Add Item** to define menu items:
   - Item Name, Description, Base Price.
   - Portion size options (e.g., *0.5 kg, 1.0 kg, 2.0 kg* or *Piece / Half Dozen / Full Dozen*).
   - **100% Eggless** indicator tag.

---

## 4. Daily Bakery Operations Guide

### Taking Walk-in & Custom Cake Orders
1. Open the **Orders** tab and tap **+ Create Order**.
2. **Select Order Type**: Choose between *Walk-in*, *Phone Order*, or *Delivery*.
3. **Add Items**: Select items from your catalog or create a custom item on the fly.
4. **Custom Cake Specifications**:
   - Specify Weight / Quantity.
   - Enter Custom Cake Message (e.g., *"Happy 5th Birthday Sam!"*).
   - Add Flavor / Customization Notes.
   - Check the **100% Eggless** box if required.
5. **Customer Details**: Select an existing customer from contacts or enter Name & Phone Number.
6. **Payment & Advance Amount**:
   - Enter Total Amount, Customization Charges, and Discount.
   - Record **Advance Amount Paid**. The app automatically calculates the **Balance Due**!
7. Tap **Save Order**.

---

### Order Lifecycle Tracking
Track active orders through 5 distinct baking stages:
```
[ Received ] ➔ [ Baking 👨‍🍳 ] ➔ [ Ready 📦 ] ➔ [ Out for Delivery 🚚 ] ➔ [ Delivered ✅ ]
```
- Tap any order in the **Orders List** to update its status or view invoice details.

---

### Sending Instant WhatsApp Receipts
1. Open the target order in **Order Details**.
2. Tap **Send Receipt via WhatsApp** (💬 icon).
3. Choose **WhatsApp** or **WhatsApp Business**.
4. BakersNest formats a clean, professional digital receipt including shop details, itemized breakdown, advance paid, and balance due, and opens WhatsApp ready to send!

---

### Viewing Financial Reports & Sales Ledgers
1. Tap the **Reports** tab.
2. View real-time analytics:
   - **Total Revenue & Net Profit**.
   - **Total Orders Completed vs Pending**.
   - **Advance Payments Collected & Outstanding Balances**.
   - **Top Selling Bakery Items Chart**.
   - Export reports for bookkeeping.

---

## 5. Data Backup, Security & Restore

### Database Encryption Security
All data stored in BakersNest is encrypted locally using **SQLCipher (AES-256 bit encryption)**. Your database keys are secured inside the device's hardware-backed **Android Keystore System**.

### Creating Local Backups
1. Go to **Settings** -> **Backup & Data**.
2. Tap **Export SQL Backup** (`.sql`) or **Export CSV Spreadsheet** (`.csv`).
3. Choose a destination folder (e.g., Downloads, Google Drive, or SD Card).
4. BakersNest generates a timestamped backup file (`BakersNestIndia_Backup_YYYYMMDD.sql` or `.csv`).

### Restoring Data on a New Device
1. Install BakersNest on the new device.
2. Go to **Settings** -> **Backup & Data** -> **Restore From Backup**.
3. Select your `.sql` or `.csv` backup file.
4. All categories, menu items, order history, and settings will be restored instantly!

---

## 6. Troubleshooting & FAQs

#### Q1: Why does the app request `READ_CONTACTS` permission?
**Answer**: This permission is optional. It allows you to select existing contacts from your phonebook when creating an order instead of typing customer details manually. Your contacts are accessed strictly locally on your device and are **never** uploaded or shared.

#### Q2: Can I use BakersNest without an internet connection?
**Answer**: **Yes!** BakersNest is 100% offline-first. All database reads, order creations, and reports run entirely on your device without internet.

#### Q3: What happens if WhatsApp is not installed?
**Answer**: You can still take orders and generate receipts. If WhatsApp is not installed, tapping the WhatsApp receipt button will give you an option to copy the receipt text to your clipboard or share it via SMS/Email.

---

*Made with ❤️ for Bakers Worldwide by the BakersNest Team.*
