# Privacy Policy for Sorted SMS

**Effective Date:** December 2026  
**Last Updated:** December 22, 2026  

---

## 1. Introduction & Overview

Sorted SMS ("we", "our", or "app") is an offline-first Android SMS/MMS organizer and personal finance tracker. It helps you sort OTPs, track bank/UPI transactions, detect potential phishing/scam links, and manage custom routing rules directly on your device.

**Core Privacy Principle:** Sorted SMS processes your messages and financial records **100% on-device**. We do **not** run analytics, crash trackers, advertising SDKs, or any developer-operated server that receives your SMS messages, OTPs, contacts, or financial data.

---

## 2. Information Processed

### A. On-Device Data (Default Mode)
All of the following data stays solely inside your device's private app storage (Room database & DataStore):
- **SMS & MMS Messages:** Read, received, sent, and organized locally when Sorted SMS is set as your default SMS handler.
- **Parsed Financial Records:** Debit/credit amounts, masked account numbers, merchant names, reference numbers, and bill reminders extracted locally from transactional SMS messages.
- **OTPs:** Extracted locally for quick copy notifications and optional auto-clear reminders.
- **Custom Rules & Preferences:** User-created filtering rules, biometric lock settings, and OTP preferences.
- **Contacts & SIM Metadata:** Used strictly on-device to display sender names and support Dual-SIM sending/labeling.

### B. Optional Encrypted Google Drive Backup
If you explicitly choose to connect your Google Account and run a cloud backup:
- **Google Account Email:** Requested via Google Sign-In solely to display your connected account in Settings and authorize access to Google Drive.
- **Encrypted Backup File (`appDataFolder`):** Your SMS records, financial records, and custom rules are compressed and **end-to-end encrypted on your device** (PBKDF2WithHmacSHA256 + AES-256-GCM) using a passphrase you choose **before** leaving your device.
- **Private Storage Scope:** The app requests only the restricted `https://www.googleapis.com/auth/drive.appdata` scope. Sorted SMS **cannot** view, read, modify, or delete any other files in your Google Drive.
- **Zero-Knowledge Passphrase:** Your passphrase is never stored on disk, never sent to Google, and never accessible to us. Neither Google nor the developer can decrypt your backup.

### C. Optional Local App-to-App Sync (Labh Mantra)
If you also install the companion **Labh Mantra** app signed with the same developer certificate, parsed debit expenses may be shared locally on-device via a signature-protected Android IPC permission (`com.acjspace.labhmantra.permission.SYNC_TRANSACTIONS`). No data leaves the device.

---

## 3. How Information Is Used

- Organizing messages into Personal, Transactions, OTPs, and Promotions tabs.
- Computing local monthly spend/income summaries and flagging suspicious/phishing links on-device.
- Backing up and restoring your **encrypted** data in your own private Google Drive AppData folder when you explicitly trigger a backup or restore.
- Exporting local CSV files only to a destination you choose via Android's Storage Access Framework.
- **Optional Non-PII Diagnostic Logs:** If you tap **"Export / Share Debug Logs (Non-PII)"** in Settings, the app generates a sanitized diagnostic log (app version, device model/Android OS, and error/lifecycle codes with numbers, emails, and URLs stripped) and opens Android's Sharesheet so you can choose whether and where to share it. Nothing is uploaded automatically.

We **do not** sell, rent, monetize, share, or transmit your SMS messages or personal data to any third party or advertising network.

---

## 4. Permissions Requested

Sorted SMS requests only the permissions required for its features:
- `READ_SMS`, `RECEIVE_SMS`, `SEND_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`: Required for functioning as Android's default SMS/MMS handler.
- `READ_PHONE_STATE`: Used for Dual-SIM identification and outbound SIM selection.
- `READ_CONTACTS`: Used locally to resolve sender display names from your address book.
- `POST_NOTIFICATIONS`: (Android 13+) Used to show incoming message and OTP copy notifications.
- `INTERNET` & `ACCESS_NETWORK_STATE`: Used **strictly** for optional, user-initiated encrypted Google Drive AppData backup and restore. Zero SMS telemetry or background tracking is performed.

---

## 5. Third-Party Services & Security

- **Google Sign-In & Google Drive API (`drive.appdata`):** Used only when you opt in to encrypted cloud backup. All communication uses TLS/HTTPS encryption.
- **No Ads or Analytics:** Sorted SMS contains no advertising SDKs, no third-party analytics, and no remote crash-reporting services.
- **Encryption:** Cloud backups are encrypted locally with AES-256-GCM before upload. Local database and preferences reside inside Android's sandboxed app storage.

---

## 6. Data Retention & Deletion

- **Local Data:** Clearing app storage or uninstalling Sorted SMS deletes all locally stored database records, parsed transactions, and custom rules.
- **Google Drive Backup:** You can disconnect your Google Account at any time in **Settings → Encrypted Cloud Backup (Drive)**. You can delete the app's hidden backup data at any time from **Google Drive → Settings → Manage Apps → Sorted SMS → Delete hidden app data**.
- **Developer Support:** Because we do not operate a backend server storing your data, we hold no copy of your SMS messages, financial data, or backup passphrase. For privacy questions, contact us below.

---

## 7. Contact Us

If you have any questions about this Privacy Policy, please contact:
- **Email:** `chinmaysjoshi@gmail.com`
- **Developer:** Chinmay Joshi
