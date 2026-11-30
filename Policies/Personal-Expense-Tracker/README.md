# Personal Expense Tracker — Android Mobile App (v6.1.32)

A lightweight, user-friendly, and modern Android mobile application built using Google's **Modern Android Development (MAD)** architecture.

---

## 📱 App Screenshots

| Dashboard | Transactions | Categories |
| :---: | :---: | :---: |
| ![Dashboard Screen](screenshot/01_Dashboard.jpg) | ![Transactions Screen](screenshot/03_Transactions.jpg) | ![Categories Screen](screenshot/04_Categories.jpg) |

| Statistics & Analytics | Advance Tools | Settings & Themes |
| :---: | :---: | :---: |
| ![Statistics Screen](screenshot/05_Stats.jpg) | ![Advance Tools Screen](screenshot/08_Advance_tools.jpg) | ![Settings Screen](screenshot/11_Settings.jpg) |

| Accounts & Net Worth | Notifications & Alerts |
| :---: | :---: |
| *Screenshot not yet captured* | *Screenshot not yet captured* |

---

## 🌟 Key Features

- **100% Offline & Privacy-Focused**: Embedded **Jetpack Room (SQLite)** database (v9) with transparent **SQLCipher AES-256 Encryption-at-Rest** and hardware-backed Android Keystore keys.
- **Biometric Security & Session App Lock**: Secure your financial data with Fingerprint / Face / PIN Unlock; once authenticated, the app remains unlocked across all screens and lifecycle transitions for the entire active session.
- **Glance Home Screen App Widget**: Home screen widget (`androidx.glance:glance-appwidget`) displaying live Net Worth overview and 1-tap app launch shortcut.
- **Modern Jetpack Compose & Material Design 3 UI**: 5 custom **Color Theme Presets** (*Indigo Royal, Emerald Mint, Ocean Sapphire, Sunset Rose, Midnight Gold*).
- **Interactive Material 3 Date Picker**: Seamless calendar date selection across all entry sheets and dialogs (*Add/Edit Transaction, Recurring Schedules, Debt Payments, Goals, Shared Expenses*).
- **Comprehensive Account & Net Worth Management**: Full CRUD support for accounts (*Checking, Savings, Credit Card, Cash, Digital Wallet, Investment*) with live balance calculation, editing, deletion protection, unified Net Worth summary, and paired **Inter-Account Transfers** logging DR/CR entries with customizable transfer dates.
- **Clean ₹0.00 First-Launch Experience**: Starts with a pristine ₹0.00 ledger, pre-seeded with 18 standard categories and 6 default accounts with zero balance. Realistic sample demo data can be loaded on-demand in Settings.
- **Multi-OEM Background & Battery Optimization**: Native hardware detection for Samsung (One UI), Xiaomi/Redmi/POCO (MIUI/HyperOS), OnePlus/Oppo/Realme (ColorOS), Vivo/iQOO, and Huawei with tailored step-by-step guidance and 1-tap shortcuts to keep bank notification listeners and Glance widgets alive.
- **Force Dark Mode Immunity**: Configured with `android:forceDarkAllowed="false"` to prevent aggressive OEM texture shaders from inverting colors or rendering invisible text.
- **Real-Time Financial Dashboard**: Total Net Balance hero card, income vs expense totals, daily spending pace, top bar Notification Bell with unread badge counter, and auto-recurring catchup engine.
- **Voice Quick Add (`🎙️`)**: Speech recognition (`RecognizerIntent.ACTION_RECOGNIZE_SPEECH`) parsing spoken sentences into amount, category, and note fields.
- **Financial Planning & Accounting Tools**:
  - 💳 **Debt Payoff Planner**: Full-width Avalanche vs. Snowball payoff strategy selector with clear APR% and momentum captions, EMI repayments split into interest (real expense) vs. principal (balance-sheet movement), and symmetric principal handling on delete/restore/edit.
  - ⚡ **Automated Transaction Rules (Inclusion & Exclusion Engine)**:
    - **Inclusion Rules**: Auto-assign Category, Account, and Tags using natural comma-separated keywords or RegEx, with optional negative matching (*"Skip if text contains: Refund, Failed"*).
    - **Exclusion Rules**: Automatically skip and ignore unwanted transactions (*OTPs, interest, refunds, reversals, spam*) from SMS, push alerts, and CSV imports.
    - **Proactive Alerts**: Detailed in-app alerts are sent to Notifications with merchant name, amount, and matched rule pattern whenever a transaction is skipped.
  - 👥 **Group Shared Expenses**: Track split shares across friends, `👥 Split` transaction item badges, filtered expense selection, and accurate reimbursement settlements.
  - 🎯 **Savings Goals & Sinking Funds**: Progress percentage bars, target dates, deposit contributions, category binding (`is_savings = 1`), target achieved badges, **Goal Deposit History (`📋`)** viewer, and full **Goal Editing (`✏️`)** support.
  - 📊 **Accounting Financial Statements**: Balance Sheet ($Assets = Liabilities + Equity$), Profit & Loss (internal transfers, reimbursements, and debt-principal moves excluded), Statement of Cash Flows, Double-Entry Trial Balance (5 Pillars, verified by a real per-account ledger check), Tax Summary, and **Native A4 PDF Export** with 2-line aligned layouts and tax disclaimer.
  - 🔄 **Dr/Cr Account Balance Reconciliation & Audit Tool**: User-triggered Dr/Cr ledger audit engine in Advance Tools that recalculates live account balances and verifies database integrity.
  - 🗑️ **Trash Bin Recovery**: Soft-delete listing (`deleted_at`), restore action, and permanent purge action.
  - 🧹 **Duplicate Transactions Cleanup**: Advanced duplicate detection (Exact Match & Date/Amount match), grouped transaction review, Keep Oldest / Keep Newest / manual multi-selection, user deletion confirmation, and soft-delete Trash Bin protection.
- **Transactions Search, Filters & Pagination**: Search query matching, Category/Account dropdown filters, 3-row card layout (Icon + Title + Amount on line 1, Badges on line 2, Date + Actions on line 3), and customizable Page Size settings (*10, 20, 50, 100, All*).
- **Account & Category Deletion Safeguards**: Protects active accounts with non-zero balances or active transactions and categories with active transactions against accidental deletion.
- **Bank Statement Importer & OCR**: Parses CSV/text bank statements and extracts receipt totals locally via on-device OCR, with integrated duplicate and exclusion rule checks.
- **Resilient Data Backup & Restore Engine (CSV / SQL / JSON)**: Full database export (CSV/SQL/JSON) and point-in-time restore via Android's native Storage Access Framework (SAF). Features atomic transaction imports, automatic format detection (JSON, SQL, CSV), intelligent backward-compatible SQL sanitization that automatically patches legacy backups from older app releases, opening-balance-anchored restores that preserve every stored balance, and a weekly in-app backup reminder (once per week when no export in 7 days).
- **Data & Demo Management**:
  - **⚡ Load Sample Demo Data**: Load realistic demo data across all modules with 1 tap.
  - **🗑️ Delete All Application Data**: Safely wipe all database tables locally.
- **Tablets, Foldables & Chromebooks**: Navigation rail on wide screens, state kept across rotation and fold/unfold, installable without telephony hardware.
- **Recurring Schedules per Account**: Each repeat posts to the account it was created with.

---

## 🔒 Security & Privacy Audit Summary

- **Zero Cloud Data Exfiltration**: All data processing is executed 100% locally on-device.
- **SQL Injection Prevention**: All database queries use Room parametrized SQLite statements.
- **Integer Overflow Protection**: Aggregate calculations use SQLite's `TOTAL(...)` 64-bit floating point function.
- **Scoped Storage & SAF**: File export/import utilizes Android's native Storage Access Framework (SAF).

---

## ⚙️ Technical Specifications

- **Architecture**: Modern Android Development (MAD) with Jetpack Compose, Material 3, Clean Architecture, Repository Pattern, and Kotlin Coroutines/Flows.
- **Minimum SDK**: Android 8.0 (API level 26)
- **Target / Compile SDK**: Android 16 / 17 (API level 36)
- **Database**: Room 2.8.5 (SQLite v9) with transparent SQLCipher AES-256 encryption at rest.

---

## 👨‍💻 Developer Information & Legal

- **App Version**: 6.1.32 (Code: 6132)
- **Developer Name**: Vipul Verulkar
- **Location**: India 🇮🇳
- **Contact Email**: `vipulverulkar@gmail.com`
- **User Documentation**: [Read the Complete User Guide](USER_GUIDE.md)
- **Tax Deductions Guide**: [Read the Tax Deductions & Relief Guide](TAX_DEDUCTIONS_GUIDE.md)
- **Privacy Policy**: [Read the Google Play-Compliant Privacy Policy](PRIVACY_POLICY.md)
- **Security & Compliance Report**: [Read the Play Policy Audit Report](SECURITY_AND_COMPLIANCE_REPORT.md)
