# Privacy Policy for GrihaSabha (गृहसभा)

**Effective Date:** August 2026  
**Last Updated:** December 25, 2026  

---

## 1. Introduction & Overview

GrihaSabha (गृहसभा) ("we", "our", or "app") is a Housing Society & Gated Community Management application developed for residents, committee members, and society managers.

This policy covers the GrihaSabha Android app and the GrihaSabha web app (PWA). We respect your privacy and are committed to protecting user data. This Privacy Policy explains what information GrihaSabha processes, how it is used, and how your data is secured.

---

## 2. Information We Collect

### A. Account Information
To provide society management functionality, the app processes:
- **User Identifier:** Phone number, alphanumeric username, or a Google Account (via Google Sign-In / Firebase Authentication) for authentication.
- **Email Address:** Collected when you sign in with Google, or when provided directly, and used solely for account identification and login.
- **Member Name:** Display name within your society directory.
- **Flat/Unit Details:** Wing and flat number, and membership type (Owner, Tenant, or Household Help), used to route your society join request to the correct approvers.
- **Society Roles:** Assigned role (Resident Member, Committee Member, Society Manager, Guard) to enforce permission boundaries.
- **Society Join Requests:** When you request to join a society, your name, flat/wing, and membership type are shared with that society's Committee/Manager (or an existing approved member of the same flat) so they can approve or reject the request.
- **Push Notification Token:** A device-specific Firebase Cloud Messaging (FCM) token is used to deliver time-sensitive alerts (e.g., a visitor at the gate, meter reading reminders) to your device. This token does not identify you personally beyond routing notifications to your device/society topic.

### B. Society Operational Data
To enable society collaboration and accounting, the app manages:
- **Utility Meter Logs:** Electricity (`kWh`) and Water (`m³`) meter reading values, dates, timestamps, and notes.
- **Financial Ledgers:** Petty cash transactions (credit/debit entries) and society expense logs.
- **Expense Bill Photos:** When a Society Manager adds an expense (if the society has enabled this), a photo of the bill or receipt is required. The photo, the expense details, and who added, verified, edited, or asked to delete the expense are stored with the society's records. Bill photos can be viewed only by the Committee/Administrators and the person who added the expense; managers see only the expenses they added.
- **Community Notices & Polls:** Notices, resident acknowledgement logs, and voting entries on society polls.
- **Tasks & Complaints:** Delegated task status logs and maintenance complaint records.

### C. Diagnostics & Usage Telemetry
To find and fix problems before they affect residents, the Android app and the web app send limited, pseudonymous diagnostics to our own server. They do not contain your name or contact details, but they are tied to a random Support ID, so events from the same install can be linked together over time (for example, to see the history of a problem you report):
- **Support ID:** A random identifier created when the app is first installed (or the web app is first opened in a browser). It is not derived from your account, phone number, email, or device hardware. It is shown on the sign-in screen so you can share it with support if you want help with a problem. Clearing app data or browser storage creates a new one.
- **App events:** Fixed event codes such as app start, a periodic heartbeat, failed syncs or network calls, push notification or intercom failures, and use of key features. Our server stores only the event code, the Support ID, a random session ID, the app version, the platform (Android or web), and a timestamp. Any other fields are filtered on the device and discarded by the server.
- **App version on requests:** Requests to our server include the app version and the Support ID. The server keeps only the Support ID, its latest app version, and when it was last seen, to know which versions are still in use.
- **Database usage counts:** Counts of database reads, writes, and live listeners, grouped by app feature area (for example, gate visitors or intercom), platform, and app version. These counts are kept as daily totals for each Support ID so we can spot an install that is using far more than expected, and they contain no document contents. Gate kiosk devices run by your society report the same counts under the kiosk device's own random Support ID.

Diagnostics **never** include names, phone numbers, email addresses, passwords, login codes (OTPs), access tokens, visitor details, flat numbers, or the contents of society records. Your app's requests to our server include both your sign-in and the Support ID, but the server does not record which account or society a Support ID belongs to, and diagnostics are not stored with your IP address. Only our platform administrators can look up an install's diagnostic history (for up to 14 days), using a Support ID you share with support; clearing app data or browser storage starts a new, unlinked Support ID. Diagnostics are stored on our own server (not shared with analytics or advertising providers) and are used only for reliability, troubleshooting, and keeping the service cost-efficient. Our server also sends automated alerts to platform administrators (for example, when many installs are still on an old app version or database usage in one feature area suddenly rises); these alerts contain only version numbers, feature areas, counts, and at most a shortened Support ID.

### D. Society Assistant (AI)
The Society Assistant is available in the web app and the Android app. Administrators and Committee members always have access. Each society's Administrator (or GrihaSabha support, when a society has no Administrator) decides whether Society Managers, Auditors, residents, and specialist roles (for example water or security managers) can also use it:
- **What each role can ask:** Residents can ask only about their own flat (dues, payment history, and their requests) and about notices, meetings, and polls; they cannot ask about other flats or the society's documents. Specialist roles can ask only about their own area. Society Managers see what the Administrator allows, as described below.
- **Answers from society records:** Questions about dues, payments, expenses, accounts, complaints, AMCs, and similar records are answered by our own server directly from the society's records. Each answer includes only what the person asking can already see in the app; for example, a Society Manager sees only the expenses they added. Common questions are recognised by our server without using any AI service.
- **Question interpretation:** If our server cannot recognise a question by itself, it sends only the question to an AI service (see Section 4) to work out what is being asked. Before it is sent, names of society members, email addresses, phone numbers, and identity or bank numbers are replaced with placeholders; flat numbers and dates are kept. The AI service never receives the society's records; the answer is calculated on our server.
- **Document questions and uploads:** Questions about uploaded documents (for example bye-laws, agreements, or notes) use relevant excerpts from those documents. Phone, PAN, Aadhaar, and bank account numbers are masked first, but other text, including names, may be included. Documents uploaded to the vault are also read by the AI service to extract their text.
- **Changes need a person to confirm:** The assistant can propose a change of a flat's owner or contact number, for example after a sale. Nothing changes until an Administrator or Committee Member reviews and confirms the proposal. The confirmed change, and who made it, is recorded in the society audit log.
- **Approval requests:** If the Administrator allows it, a Society Manager can ask for changes such as AMC payments, expenses, staff billing terms, or a flat's owner details. These are not applied straight away: the request is stored on our server with the requester's name, the request details, and the time, and the Administrator gets a push notification. The Administrator approves or rejects it, and the decision, who made it, and when, are kept with the request.
- **Daily usage limits:** To keep the service fair, each society has a daily limit on questions that need the AI service, shared between groups of roles. Our server keeps only a count of such questions per society and role group for each day (not the questions or answers themselves), and deletes these counts after 31 days.
- **Notes and records saved through the assistant:** Committee members, Society Managers, and Administrators can ask the assistant to record things such as a flat's requests and follow-ups (for example a permission request or documents asked for), activities (for example a document copy shared with someone), AMC payments, and society expenses. The assistant shows a preview first, and nothing is saved until the person confirms it. Saved notes keep the text as typed, which may include names, together with the date and the name of the person who saved them. They are stored with the society's records on our server, are not synced to residents' devices, and are visible only to Committee members, Society Managers, and Administrators of that society (expense entries follow the usual expense permissions). If our server cannot tell what kind of note it is, the note is sent to the AI service with names, contacts, and identity numbers masked, only to suggest a short title and type.

---

## 3. How Information Is Used

Data processed by GrihaSabha is strictly used for the core functionality of housing society administration:
- Authenticating users into their designated housing society.
- Displaying utility consumption metrics and running financial balances.
- Transmitting society notices, poll results, and task updates.
- Maintaining transparency via society audit logs.
- Answering Society Assistant questions as described in Section 2D.
- Sending automatic dues reminders, if the society's Administrator turns them on: residents of a flat with overdue maintenance get a push notification with the overdue amount. Our server records when each flat was last reminded, so the same flat is not reminded again too soon.
- Detecting crashes, failed syncs, and unusual database usage through the pseudonymous diagnostics described in Section 2C.

We **do not** sell, rent, monetize, or trade any personal or society data with third parties or advertising networks.

---

## 4. Third-Party Services & Data Transfers

- **Google Play Services:** Used for app distribution, updates, and standard Play Store diagnostics.
- **Google Sign-In / Firebase Authentication:** Used as an optional login method. Google shares your email address and basic profile info with the app upon your consent; this is verified against Google's own servers and never stored by any third party other than Google and our backend.
- **Firebase Cloud Messaging (FCM):** Used to deliver push notifications (visitor alerts, meter reminders, society notices, dues reminders, and Society Assistant approval requests) to your device via Google's infrastructure.
- **AI Services (OpenRouter and Google Gemini):** Used only for the Society Assistant (Section 2D): to work out what a question is asking or what kind of note is being saved (with names, contacts, and identity numbers masked), to answer questions about uploaded documents, and to read the text of uploaded documents. These services are not given the society's account, payment, or expense records, and they are not used for advertising.
- **HTTPS Encryption:** All network traffic between GrihaSabha and the society backend server is encrypted using Transport Layer Security (TLS/HTTPS).
- **No Third-Party Advertising:** GrihaSabha does **not** include any third-party ads (AdMob, Facebook Ads, etc.) or user-tracking ad trackers.

---

## 5. Data Retention & Deletion

- **Society Records & Bill Photos:** Expense entries and their bill photos are kept as part of the society's financial records for as long as the society uses GrihaSabha, unless an Administrator deletes the expense. Changes are recorded in the society audit log.
- **Local Data Storage:** App settings and local data are stored securely in Android's private app storage (Room Database / Encrypted DataStore).
- **Diagnostics:** Diagnostic events, per-Support ID daily usage counts, and Support ID last-seen records are automatically deleted after 14 days. Aggregate database usage counts contain no identifiers and may be kept longer for capacity planning.
- **Account & Data Deletion:** Users or Society Administrators can request account or society data removal by contacting society administration or emailing support at `chinmaysjoshi@gmail.com`.

---

## 6. Permissions Requested

GrihaSabha requests minimal required permissions:
- `INTERNET` / `ACCESS_NETWORK_STATE`: Required to sync society data with the backend server.
- `POST_NOTIFICATIONS`: (Android 13+) Required to deliver local notifications for society notices, reminders, task updates, and visitor gate alerts.
- `VIBRATE` / `WAKE_LOCK`: Used to get a resident's attention for a time-sensitive visitor alert at the gate.
- **Camera / Photo Picker:** Used only when you choose to photograph or attach a bill for an expense. Only the photo you take or pick is uploaded; the app does not access the rest of your gallery.
- `RECORD_AUDIO` / `MODIFY_AUDIO_SETTINGS`: Used only during a gate intercom call you place or answer, to carry live audio between the resident and the gate. Calls are not recorded or stored.

---

## 7. Contact Us

If you have any questions or feedback regarding this Privacy Policy, please contact us:
- **Email:** `chinmaysjoshi@gmail.com`
- **Developer:** Chinmay Joshi
