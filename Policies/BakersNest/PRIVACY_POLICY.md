# Privacy Policy for BakersNest

**Effective Date:** November 14, 2026
**Last Updated:** November 30, 2026

This Privacy Policy describes how **BakersNest** ("we", "us", or "our") handles information when you use the BakersNest mobile application (the "Application"). BakersNest is an offline-first bakery point-of-sale and order-management tool for small bakeries and home bakers.

**Developer contact:** BakersNest · Email: vipulverulkar@gmail.com · Bengaluru, India

---

## 1. Overview

BakersNest is designed to work **fully offline**. We do not operate user accounts, servers, analytics, advertising SDKs, or tracking tools.

**We do not collect, transmit, sell, or share your information with us or any third party for our own purposes.** Business data you enter (shop profile, customers, orders, menu, message templates) is stored **only on your device** in an encrypted database.

Information leaves your device only when **you** choose to send or export it:

- **WhatsApp messages** you tap to send (processed by WhatsApp/Meta under their policies).
- **Backup files** (`.sql` / `.csv`) you export and handle yourself.

---

## 2. Information Stored on Your Device

When you use the Application, the following information is stored **locally on your device only**:

| Data | Purpose | Leaves device? |
|---|---|---|
| Shop profile (name, tagline, contact, FSSAI/GST numbers, eggless setting) | Receipts, branding, WhatsApp messages | Only inside WhatsApp messages and backup files **you** send/export |
| Message templates | Custom wording of WhatsApp messages | Only inside WhatsApp messages and backup files **you** send/export |
| Customers (name, phone, email, address, notes) | Order management | Only inside WhatsApp messages and backup files **you** send/export |
| Orders, order items, payments, delivery details | Order management, reports | Same as above |
| Menu items, categories | Catalog management | Same as above |
| App theme choice | Display preference | Never |

No information is transmitted to us. There is no sync, cloud backup, crash reporting, analytics, or advertising in the Application.

---

## 3. Device Permissions

| Permission | Purpose | How it is used |
|---|---|---|
| `READ_CONTACTS` | Let you pick **one** contact from your phonebook to pre-fill a customer's name and phone number | Used only when you tap "Import Phonebook"; the system contact picker opens and only the contact **you select** is read. Contact lists are never read in bulk, never stored beyond the customer record you create, and never transmitted by us. |
| `POST_NOTIFICATIONS` (Android 13+) | Show the optional morning **delivery-day reminder** listing that day's orders | Requested only when you turn on *Delivery reminders* in Settings. Notifications are created on your device from your own order data; there is no push server and nothing is sent to us. |
| `USE_BIOMETRIC` (`USE_FINGERPRINT` on older Android) | Optional **App Lock** (fingerprint, face or device PIN) | Used only if you turn on App Lock. Android handles the check; the Application never sees or stores your fingerprint, face data or PIN. |

You can grant or revoke these permissions at any time in your device Settings. The Application works fully without them (you can type customer details manually, and reminders and App Lock are optional).

No other sensitive permissions are used. The Application does not access location, camera, microphone, SMS, call logs, or nearby devices.

**Background work (optional, off by default):** if you turn them on, the Application uses Android's WorkManager to run two scheduled jobs on your device: a **daily automatic backup** that writes a backup file into a folder you choose, and the **delivery-day reminder** notification described above. Both work entirely offline and send nothing to us. Turning them off in Settings cancels them.

---

## 4. Third-Party Services

- **WhatsApp / WhatsApp Business (Meta):** Tapping a WhatsApp button opens the official WhatsApp app on your device with a pre-filled message (order receipt, status update, payment reminder, or greeting). The message content is transferred **directly on your device** from BakersNest to WhatsApp at your explicit tap. Meta's handling of that content is governed by [WhatsApp's Privacy Policy](https://www.whatsapp.com/legal/privacy-policy). We receive nothing.
- **Phone dialer:** Tapping a call button opens your device's dialer with the customer's number. No call data is collected.
- **Google Play In-App Review:** About once a month, the Application may ask Google Play to show its rating dialog. If you choose to leave a rating or review, it is submitted by Google Play under your Google account and governed by [Google's Privacy Policy](https://policies.google.com/privacy). The Application never sees whether you rated it or what you wrote, and sends none of your bakery data to Google. Tapping **Rate us on Google Play** in Settings simply opens the Play Store listing.
- **No other third parties:** No ads, analytics, crash reporters, social SDKs, payment processors, or cloud providers are integrated.

---

## 5. Backup Files

The Application can export backup files (`.sql` / `.csv`) to a location **you** choose, and import them back. Backup files contain your business data above, including customer names and phone numbers, in **unencrypted** form so they stay portable and restorable.

- Backup files are created only when you explicitly export them.
- **You are responsible for backup files once exported.** If you send, upload, or share a backup file, its contents are governed by wherever you put it.
- Deleting a backup file from your storage removes that copy permanently.

---

## 6. Data Security on Your Device

- **Encrypted database:** Business data is stored using SQLCipher (AES-256).
- **Key protection:** Encryption keys are generated on-device and kept in the hardware-backed Android Keystore via `EncryptedSharedPreferences`. If secure storage is unavailable, the Application refuses to store sensitive data in plaintext.
- **No device backup:** Application data is excluded from automatic cloud device backups (`allowBackup="false"`), so your encrypted database is not copied to your Google account.

No method of storage is completely secure, but the Application is designed so that a lost or stolen device exposes nothing beyond what your device's own lock screen already protects.

---

## 7. Data Retention, Access & Deletion

- Because there are no accounts and no servers, **you control retention entirely**.
- **View / correct:** All data is viewable and editable inside the Application (customers, orders, menu, shop profile, templates).
- **Delete everything:** Use *Settings → Clear Orders & Transactions*, clear the Application's storage in your device Settings, or uninstall the Application. Uninstalling permanently removes the local database and preferences from your device.
- **Your copies:** Messages already sent through WhatsApp and backup files you exported or shared are outside the Application and must be deleted where you put them.

---

## 8. Children's Privacy

BakersNest is a business-management tool for bakery owners and staff and is not directed at children under 13. We do not knowingly collect personal information from children. Because all data entry is done by the app user on their own device, any information about minors would only ever exist if the user themselves entered it.

---

## 9. Your Rights

Depending on your jurisdiction (e.g., GDPR, DPDP Act 2023 for users in India), you may have rights to access, correct, delete, or restrict processing of personal data. Since all data resides on your device under your control, you can exercise these rights directly in the Application at any time as described in Section 7. For any question, contact us at the address above and we will respond within a reasonable time.

---

## 10. Changes to This Policy

We may update this Policy to reflect legal requirements or app functionality (for example, if new export formats or integrations are added). Material changes will be reflected in an updated "Last Updated" date above and, where appropriate, noted in the app's release notes. Continued use of the Application after a change constitutes acceptance of the updated Policy.

---

## 11. Contact Us

For privacy questions, requests, or complaints:

- **Email:** vipulverulkar@gmail.com
- **Developer:** BakersNest, Bengaluru, India

If you remain dissatisfied, you may lodge a complaint with your local data-protection authority.
