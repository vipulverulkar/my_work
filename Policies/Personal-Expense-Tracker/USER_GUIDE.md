# 📱 User Guide — Personal Expense Tracker Mobile App (v6.1.32)

Welcome to the **Personal Expense Tracker** Android mobile application! This guide provides a detailed walkthrough of all features, themes, multi-currency settings, date preferences, transaction editing, recurring schedules, financial planning tools, and backup/restore workflows.

---

## 🔒 Privacy, Security & Offline First

- **Zero Registration or Account Required**: Open the app and start tracking immediately.
- **SQLCipher AES-256 Database Encryption**: All database records on disk are transparently encrypted at rest with hardware-backed Android Keystore keys.
- **Biometric App Lock**: Secure your financial data with Fingerprint / Face Unlock before displaying records.
- **100% Offline Storage**: All transactions, categories, budgets, debts, goals, and recurring schedules are stored strictly on your device in an embedded Room SQLite database. Zero cloud syncing or external telemetry.

---

## 📱 App Walkthrough & Screenshots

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

## 🧭 Main Navigation & Tools Overview

The bottom navigation bar provides 1-tap access to 5 primary screens. On tablets, unfolded foldables, Chromebooks and wide app windows the same 5 tabs move to a **navigation rail on the left**:

| Tab | Icon | Description |
| :--- | :---: | :--- |
| **Dashboard** | 📊 | Real-time balance hero card, first-launch setup reminder, income vs expense totals, daily spending pace, top bar Notification Bell, and `⚙️` Settings access. |
| **Transactions** | 🧾 | Full transaction ledger with search, segmented filters, in-app editing (`✏️`), Voice Quick Add (`🎙️`), and Top Bar menu (`⋮`). |
| **Categories** | 🏷️ | Manage Income & Expense categories, color badges, and savings goal indicators. |
| **Stats** | 📈 | Daily average spend, 6-Month Cash Flow Trend chart, financial health pulse, top expense, and category breakdowns. |
| **Advance** | ⚙️ | Bank Statement Importer, Financial Planning tools (Debts, Rules, Shared Splits, Goals, Reports, Trash, Duplicate Cleanup), CSV/SQL/JSON Backup/Restore. |


### Tablets, Foldables & Chromebooks
- The app fills the whole screen in portrait and landscape, in split-screen and in desktop windows.
- Forms and dialogs keep what you typed when you rotate, fold or unfold the phone, or resize the window.
- Works with a physical keyboard, mouse, trackpad and stylus.

---

## 🚀 1. Clean First-Launch Experience & Onboarding

When installing the app for the first time:
- **Clean ₹0.00 Pristine Ledger**: Starts with an authentic clean slate of ₹0.00 Net Balance, ₹0.00 Income, and ₹0.00 Expenses. No unwanted dummy transactions cluttering your financial records.
- **Pre-Configured Categories & Accounts**: Automatically pre-seeds 18 standard expense/income categories (*Food, Rent, Salary, Utilities, etc.*) and 6 foundational zero-balance accounts (*Cash, Checking, Savings, Credit Card, Digital Wallet, Investment*) so you can start logging immediately.
- **On-Demand Demo Data (Optional)**: If you want to preview charts, trends, and statistics before adding your own data, sample showcase transactions can be loaded on-demand anytime from Settings.
- **Multi-OEM Background & Autostart Optimization**: Tailored instructions for Xiaomi, Samsung, OnePlus, Oppo, Realme, Vivo, and Huawei to ensure seamless notification capture and persistent home screen widget updates.
- **Safety Guarantee**: Existing users updating the app will **never** have their real data overwritten or modified.

---

## 🏦 2. Accounts & Net Worth Management

Tap the **✨ Total Net Balance Hero Card** or **Accounts Quick Action** on the Dashboard:
- **Total Net Worth Overview**: Calculates your aggregate liquid wealth and net cash across all active bank, wallet, and investment accounts.
- **Add Account**: Tap the **`+ Add Account`** button to create a new account:
  - **Account Name**: Name your account (*e.g., HDFC Salary, SBI Savings, Zerodha Demat, ICICI Credit Card*).
  - **Account Type Dropdown**: Clean, compact grouped dropdown to select your account classification:
    - **Banking & Cash**: `Savings`, `Checking`, `Cash`, `Digital Wallet`
    - **Savings & Deposits**: `Fixed Deposit (FD)`, `Emergency Fund`
    - **Investments & Wealth**: `Stocks / Demat`, `Mutual Funds`, `Retirement (EPF/NPS)`, `Crypto`, `Gold / Metals`
    - **Loans & Credit (Debts)**: `Credit Card`, `Personal Loan`, `Home Loan`, `Auto Loan`
    - **Custom**: Type any custom account type (*e.g., Chit Fund, Sinking Fund*).
  - **Asset vs Liability Indicator**: Live feedback badge indicating whether the account is an **Asset** (adds to Net Worth) or **Liability / Debt** (deducted from Net Worth).
  - **Starting Balance (Editable at Creation)**: Enter the opening balance when creating a new account.
- **Edit Account (`✏️`)**: Tap the edit pencil icon on any account card to modify the name, account type, or financial institution. When editing an existing account, the balance field is **read-only** and displays the live balance calculated automatically from logged transactions.
- **Inter-Account Transfer**: Tap **`Transfer`** on the Accounts screen to move funds between accounts (*e.g., Checking ➔ Savings, or Checking ➔ Credit Card to pay it down*):
  - **Source & Destination Dropdowns**: Select origin and destination accounts.
  - **Amount & Date Picker**: Specify the transfer amount and pick any date via the Material 3 Date Picker.
  - **DR/CR Ledger Entries**: Automatically creates a paired Debit (DR) expense entry on the source account and a Credit (CR) income entry on the destination account, categorized under `Transfer` and linked with a `tr-*` UUID group prefix.
  - **Books stay clean**: Transfers move money without counting as income or spending — they never inflate your income/expense totals, and paying down a card or loan reduces what you owe while cash advances work in reverse. Deleting, restoring, or editing one leg always applies to the whole pair.
- **Delete Account (`🗑️`)**: Unused accounts with a ₹0 balance and no active transactions can be deleted. Accounts with active transactions or non-zero balances are protected against accidental deletion.

---

## 💵 3. Recording, Editing, Voice Quick Add & Scheduling

### Manual Entry
1. Tap the **`+` (Floating Action Button)** on the Dashboard or Transactions screen.
2. Select **`Expense`** or **`Income`**.
3. Enter the **Amount** in your selected currency (*e.g., ₹, $, €, £, ¥, A$*). Amount fields accept numbers only, with up to 2 decimals. A decimal comma (`12,50`) is understood, and pasted values like `1,234.50` are cleaned up.
4. Select the **Category** from the dropdown menu.
5. **Account / Payment Method**: Automatically selects your primary account showing its live balance. Tap to switch accounts—account balances adjust automatically upon saving!
6. **Date Selection**: Tap the **Date** field to open the native **Material 3 Calendar Date Picker**. Select any past or current date with 1 tap (no manual date text typing required).
7. *(Optional)* Choose a **Repeat / Schedule** frequency (**One-time**, **Daily**, **Weekly**, **Monthly**, **Yearly**). Every repeat posts to the **account you picked** in step 5. If that account is later deleted or deactivated, repeats fall back to your primary account. A back-dated start catches up all missed periods at once.
8. Enter an optional **Note / Description** (*e.g., Swiggy Lunch, House Rent*).
9. **🧾 Tax Deductible Toggle**: Switch on **Tax Deductible** if the expense qualifies for income tax deductions (*e.g., Section 80C PF/ELSS, Section 80D health insurance, HRA rent, or business expense*). A distinct `🧾 Tax` badge will appear on the transaction in the ledger, and it will be aggregated in the **Tax Deductions Summary** report and PDF export.
10. Tap **`Save Transaction`**.

### Voice Quick Add (`🎙️`)
1. On the Add/Edit Transaction sheet, tap the **Microphone (`🎙️`)** icon.
2. Speak your expense naturally (*e.g., "Spent 250 rupees on groceries at D-Mart"*).
3. The speech parser auto-fills the amount, transaction type, and description!

### In-App Editing (`✏️`), Search & Ledger Pagination
1. **Search & Filters**: On the Transactions screen, search by note/description or filter by Category, Account, and Type (*All, Expense, Income, Recurring*).
2. **3-Row Transaction Cards**: Clean layout displaying:
   - **Line 1**: Icon + Merchant/Description + Amount
   - **Line 2**: Category, Account, and Tax Badges
   - **Line 3**: Transaction Date on left | Edit (`✏️`) & Delete (`🗑️`) action buttons on right.
3. **Custom Page Size & Ledger Pagination**: Customize the page size in **Settings** (*10, 20, 50, 100, or All*). Use the bottom pagination control bar (*Prev, Next, Page X of Y*) to browse transactions smoothly.

---

## 💳 4. Financial Planning & Accounting Tools (Advance Tools)

Access these modules under the **Advance** tab:

### A. Bank Statement Import
- **Bank CSV Statement Importer**: Automate transaction logging by importing bank CSV statement files with intelligent duplicate skipping and exclusion rules.

### B. Financial Planning Tools
- 🎯 **Monthly Category Budgets**: Set spending caps, customize budget amounts, and track monthly spending progress per category.
- 🎯 **Savings Goals & Sinking Funds**: Sinking fund targets, real-time progress percentage bars, target dates selected via date picker, category binding (`is_savings = 1`), deposit contributions, **Achieved 🏆** badges, remaining target calculations, **Goal Deposit History (`📋`)** viewer (to inspect all contributions, dates, accounts, and amounts for a specific goal), full-width side-by-side action bar (`📋 History` & `+ Contribute`), and full **Goal Editing (`✏️`)** support.
- 💳 **Debt Payoff Planner**: Track outstanding loan principals, APR interest rates, due days, full-width Avalanche vs. Snowball payoff strategy selector with clear APR% and speed captions, and record EMI repayments using the integrated date picker. Each payment is split into its interest part (a real expense) and its principal part (cash moved against the loan, not an expense), so expenses are never overstated.
- 👥 **Group Shared Expenses**: Track split shares across friends, per-person pending balances, `👥 Split` transaction item badges, filtered expense transaction picker, single split settlements, and bulk person settlements. Reimbursements offset the original spend (they reduce that category's cost) instead of counting as income, and deleting or editing entries keeps every balance consistent.

### C. Accounting Tools
- 📊 **Accounting Financial Statements**: Tabbed formal statements: **Balance Sheet** ($Assets = Liabilities + Equity$), **Profit & Loss Statement** (internal transfers, reimbursements, and debt-principal moves excluded), **Statement of Cash Flows**, **Double-Entry Trial Balance (5 Pillars)** — now backed by a real per-account ledger check instead of a forced balance — **Tax Deductions Summary** *(see [Tax Deductions Guide](TAX_DEDUCTIONS_GUIDE.md))*, and **Export A4 PDF Report**. Statements feature aligned 2-line layouts for clear figure presentation.
- 🏦 **Accounts & Net Worth**: Full CRUD support for accounts (*Checking, Savings, Credit Card, Cash, Digital Wallet, Investment*) with live balance calculation and a unified Net Worth summary.
- 🔄 **Reconcile Dr/Cr Account Balances Tool**: User-triggered audit program in Advance Tools that calculates exact net Dr/Cr flows for each account, updates account balances in SQLite, and performs full database integrity checks.
- ⚡ **Automated Transaction Rules (Inclusion & Exclusion)**:
  - **Inclusion Rules (`📥 Include`)**: Match keywords or patterns (comma-separated like `Swiggy, Zomato, Uber` or regex) in notes, merchant names, or the **sender** (bank SMS ID like `HDFCBK`) to auto-assign Category, Account, and Tags. Auto-added SMS and payment-app entries go to the rule's account.
  - **How matching works**: the newest rule is checked first and the first match wins. Words match anywhere and ignore case, so `Ola` also matches "Coca-Cola"; use a longer word if that happens. A **Sender** rule checks only the sender.
  - **Negative Matching (`Except when...`)**: Add optional negative filters (e.g. `Refund, Failed, Cancelled`) to prevent miscategorization when those words appear.
  - **Exclusion Rules (`🚫 Exclude`)**: Automatically skip and ignore unwanted transactions (e.g. `OTP, Interest, Reversal, Spam`) during SMS reading, push notification alerts, and CSV/bank statement imports.
  - **Skipped Transaction Alerts**: Whenever an exclusion rule drops a transaction, an in-app alert is sent to **Notifications & Alerts** detailing the merchant name, amount, and the matched rule pattern.
  - **Filter Views & Bulk Apply**: Use top chips to filter rules by **`All`**, **`📥 Include`**, or **`🚫 Exclude`**. Tap **`Apply Inclusion Rules to All`** to categorize all existing records retroactively. If a rule moves an entry to another account, both account balances update. For auto-added entries, only the shop name is checked, not the full SMS text.

### D. Data Maintenance & Cleanup
- 🧹 **Duplicate Transactions Cleanup**: Scan your ledger for redundant or duplicate transactions with customizable matching rules:
  - **Exact Match**: Matches records having identical Date, Amount, Type, and Note.
  - **Date & Amount**: Matches records having the same Date and Amount (regardless of variations in merchant descriptions).
  - **Interactive Selection**: Review grouped duplicates with clear badges for the *Original (Oldest)* record vs *Copies*. Use quick buttons (**Keep Oldest**, **Keep Newest**, **All**, **Clear**) or toggle checkboxes per transaction.
  - **Safe Deletion & Confirmation**: Requires confirmation showing the total count and monetary amount before soft-deleting items into the Trash Bin and adjusting linked account balances. Recover anytime from the Trash Bin shortcut.
- 🗑️ **Trash Bin Recovery**: View soft-deleted transactions (`deleted_at`), restore them, or permanently purge them.

---

## 📱 5. Bank Statement & Receipt Imports

### A. Bank Statement CSV Import
1. Tap the Top Bar menu (`⋮`) on the Transactions screen (or use Advance tools) and select **`Import Bank Statement`**.
2. Pick a statement file (*from HDFC, SBI, ICICI, etc.*) or paste statement text.
3. Review the parsed list and tap **`Import Transactions`**.

### B. Receipt Scanner (OCR)
1. Tap the Top Bar menu (`⋮`) on the Transactions screen and select **`Scan Receipt (OCR)`**.
2. Capture a photo or select a receipt from your device storage to automatically extract date, merchant, and total amount.

---

## 🎨 6. Settings & System Preferences

Settings are organized into 6 structured functional sections:

### 1. Appearance & Theming
- **Color Theme Presets**: Choose an app theme color scheme (*Emerald Mint, Royal Indigo, Warm Amber, Rose Blossom*).

### 2. General & Regional Preferences
- **Currency Symbol**: Select your currency (**`₹`**, **`$`**, **`€`**, **`£`**, **`¥`**, **`A$`**).
- **Date Display Format**: Choose how dates appear across the app (*DD/MM/YYYY*, *MM/DD/YYYY*, or *DD MMM, YYYY*).
- **Financial Year Start Month**: Choose April 1 for Indian FY (Apr-Mar) or Jan 1 for Calendar Year (Jan-Dec).
- **Transactions Page Size**: Set default ledger items per page (*10, 20, 50, 100, or All (No Pagination)*).

### 3. Automation & Device Optimization
- **Bank Notification Access**: Real-time UPI & bank SMS/push alert detection with live listener status and Google Play compliant disclosure. Grouped alerts are added one by one. Chat apps (WhatsApp, Telegram, Signal and others) are never read as bank alerts while *Bank senders only* is on. If the same payment arrives by SMS and by notification, it is added once, without a "duplicate" alert.
- **SMS Parsing**: Teach the app which sender IDs, expense/income words, and currency symbols mark a bank SMS or payment alert. Changes apply to new SMS and notifications. Includes **Try a message** (paste a sample SMS to test your edits before applying) and **Per-sender overrides** (give one bank its own keywords; first match wins, blank fields inherit the global lists).
- **Multi-OEM Background & Battery Optimization**: Native hardware detection for Samsung (One UI), Xiaomi/Redmi/POCO (MIUI/HyperOS), OnePlus/Oppo/Realme (ColorOS), Vivo/iQOO, and Huawei with tailored step-by-step guidance and 1-tap shortcuts to keep bank notification listeners alive.

### 4. Security & App Lock
- **Screen Unlock / Biometric Lock**: Secure session lock requiring device lock (PIN, pattern, fingerprint, face) on app open. While it is on, the app shows blank in Recent apps and screenshots / screen recording of it are blocked.
- **"Can't open your data" screen**: If the phone's secure key that unlocks your encrypted data can't be read, the app shows this screen instead of crashing. **Try again** retries (restarting the phone can help). Only if the key is actually damaged does **Start fresh** appear: it opens the app empty so you can restore a backup. Your old data file and key are set aside on the phone, never deleted.

### 5. Backup & Data Management
- **🔒 Password-protect backup (recommended)**: Saves a full backup of everything (accounts, transactions, budgets, schedules, goals, debts, rules) as `expense_tracker_backup_YYYY-MM-DD.etbk`, encrypted with a password you choose (at least 8 characters, entered twice). Only that password can open it. **A forgotten password cannot be recovered.**
- **Export to spreadsheet (CSV)**: Your transactions as a CSV file to open in Excel or Google Sheets, or to send to an accountant. Includes each entry's account and whether it is a transfer, and can also be restored. Not encrypted.
- **Restore Backup (Protected / JSON / SQL / CSV)…**: Pick a backup file from your phone, Downloads or Google Drive (Advance → Restore also lets you paste backup text). Old unencrypted backups and bank-statement CSVs still work.
- **Advanced: unencrypted backup (JSON / SQL)**: Collapsed by default. Plain full backups, mainly for the desktop app, or as a copy you keep somewhere safe in case you forget your backup password. **Anyone who gets these files can read your data.**

#### How to restore a password-protected backup
1. Install and open the app. On a new phone, first copy the `.etbk` file to the phone or to Google Drive.
2. Go to **Settings → Backup & Data Management → Restore Backup (Protected / JSON / SQL / CSV)…** (or **Advance → Restore**).
3. Choose the `.etbk` file. The app recognises it and shows **Protected backup**.
4. Enter the password and tap **Open** (it takes about a second).
5. "Backup restored successfully!" confirms it.

- **Wrong password**: "Wrong password, or the file was changed" appears and you can try again. Nothing on the phone changes until the password is right. Cancel leaves your data as it is.
- **What a restore replaces**: transactions, budgets, recurring schedules and shared expenses on the phone are replaced by the backup's (a point-in-time restore, so balances always match the listed entries). Accounts and categories from the backup are added or updated; ones that exist only on the phone are kept.
- **Moving to a new phone**: Android does not copy this app's data automatically, because the database is locked to the old phone's security chip. Use a password-protected backup.
- **🔁 Automatic weekly backup (optional)**: Turn on the **Automatic weekly backup** switch and pick a folder once (a folder on the phone, an SD card, or Google Drive — whatever the system picker offers). The app then saves an **encrypted** backup to that folder about once a week, on its own, in addition to any manual backups. You set a password when you turn it on; every automatic file is encrypted with it (and only it can open them — a forgotten password cannot be recovered). The password is stored protected by the phone's secure hardware (Android Keystore), never in plain text. The app keeps the four most recent automatic backups and removes older ones. It runs when you open the app (there is no background activity), so the file is written on the first launch after a week has passed. Turning the switch off removes the folder access and the stored password.
- **Weekly Backup Reminder**: The Dashboard checks once per launch and posts one "Weekly Backup Reminder" in-app notification when no backup or export (protected, CSV, JSON or SQL) exists in the last 7 days; a fresh one clears it for another 7 days. A successful automatic backup also counts, so the reminder stays quiet while automatic backup is on.
- **⭐ Rate on Google Play**: Once in a while (at most once a month, never in the first week) the app invites you to rate it on Google Play. Choosing *Rate on Google Play*, *Later*, or *No thanks* is remembered. The prompt opens the external Play Store app; the app itself sends nothing online.
- **Sample Demo & Stress Testing**:
  - **⚡ Load Sample Demo Data**: Load sample accounts, transactions, debts, goals, rules, and notifications on demand. Sample transactions carry the tag `#sample-data`, and deleting sample data removes only those rows (to the Trash Bin), never your own entries, even ones with the same note such as "House Rent".
  - **🚀 Bulk Load Test (10,000 Txns)**: Atomic benchmark generator stress testing Room SQLite and Compose rendering.
- **Danger Zone**:
  - **🗑️ Delete All Application Data**: Clear all database tables with confirmation, restoring a clean ₹0.00 slate with standard categories.

### 6. About & Compliance
- **App Version**: Version 6.1 (Companion v6.1.32)
- **Developer Information**: Vipul Verulkar, India 🇮🇳 (`vipulverulkar@gmail.com`)
- **100% Offline Data Safety**: Zero network transmission, zero cloud tracking, local-only storage.
- **Privacy & Compliance Policy**: In-app policy viewer.

---

*Thank you for using Personal Expense Tracker! Track smart, save more.*
