# Privacy Policy

**App Name:** Lendy  
**Developer:** Truong Phuong Nam  
**Contact:** phuongnamtruong.it@gmail.com  
**Effective Date:** May 18, 2026  
**Last Updated:** May 18, 2026

---

## 1. Introduction

Lendy ("we", "our", or "the app") is a personal finance app that helps you track money you lend to and borrow from people in your life. This Privacy Policy explains what information we collect, how we use it, and your rights regarding your data.

---

## 2. Information We Collect

### 2.1 Information You Provide

All personal financial data you enter is currently stored **locally on your device only** and is not uploaded to any cloud service:

- **Contact information**: Names and optional phone numbers of people you lend to or borrow from
- **Transaction data**: Amounts, transaction types (lend/borrow/collect/repay), dates, due dates, and personal notes
- **Debt records**: Outstanding balances, repayment status, and transaction history

### 2.2 Automatically Collected Information

- **Anonymous Device ID**: A randomly generated identifier stored locally on your device. This ID is used solely to authenticate requests to our AI parsing service and to enforce daily usage limits for that feature. It is never linked to your identity or financial data.

### 2.3 AI-Powered Input (Smart Add Feature)

When you use the "Smart Add" feature to enter transactions using natural language (e.g., *"Lent John $50 for lunch"*):

- The text you type is sent to our secure AI parsing service to extract transaction details.
- To process your text, our backend uses the Google Gemini API (a large language model service). Only the text you enter in the Smart Add field is transmitted; no financial records, contact names, or other app data are included.
- **This text is not retained on our servers or by the AI provider after processing.**
- Requests are authenticated using industry-standard cryptographic signatures to prevent unauthorized access.
- The parsed result (amount, person name, date, type) is returned to your device and saved locally.

---

## 3. Third-Party Services

Lendy integrates the following third-party services, each with their own privacy practices:

### 3.1 Google AdMob (Advertising)

Lendy displays advertisements provided by Google AdMob.

- AdMob may collect and use data to serve personalized ads, including device identifiers (such as IDFA on iOS), IP address, and app interaction data for ad measurement and personalization.
- **In the European Economic Area (EEA) and United Kingdom**: We use Google's User Messaging Platform (UMP) to collect your consent before serving personalized ads. You may opt out of personalized ads at any time.
- **On iOS**: We request permission via Apple's App Tracking Transparency (ATT) framework before tracking your activity for ad personalization. You may decline this permission.
- If you opt out, you will still see ads, but they will not be personalized.
- See [Google's Privacy Policy](https://policies.google.com/privacy) for details on how AdMob processes data.

### 3.2 Firebase Crashlytics

Lendy uses Firebase Crashlytics on Android and iOS to detect and report app crashes.

- Crash reports include anonymous technical information (stack traces, device model, OS version, app version).
- Crash reports do **not** include your financial data, contact names, or any personally identifiable information.
- See [Firebase Privacy Policy](https://firebase.google.com/support/privacy) for details.

### 3.3 AI Parsing Backend

Our AI transaction parsing feature is processed through our secure backend service.

- Only the text you enter in the Smart Add field is transmitted.
- No financial records, contact names, or other app data are sent to our backend.
- All requests are encrypted in transit (HTTPS).

### 3.4 Google Gemini API (AI Processing)

The text you enter in the Smart Add feature is processed by the Google Gemini API to extract structured transaction details.

- Only your Smart Add text input is sent to Google's API. No other app data is transmitted.
- Google does not retain this text after processing, in accordance with their API data usage policies.
- See [Google's Privacy Policy](https://policies.google.com/privacy) for details.

---

## 4. How We Use Your Information

| Data | Purpose |
|------|---------|
| Financial records (contacts, transactions, debt records) | Core app functionality — tracking, calculating balances, displaying history |
| Anonymous device ID | Authenticating AI parsing requests and enforcing daily usage limits |
| Smart Add text input | Processing via AI to extract transaction details |
| Crash reports | Identifying and fixing app bugs |
| Ad data | Serving relevant advertisements |

We do **not**:
- Sell your personal data to any third party
- Use your financial data for advertising targeting
- Share your contact names or transaction data with any third party
- Store your personal financial data on any server

---

## 5. Data Storage and Security

- **All personal financial data** (contacts, transactions, debt records) is currently stored exclusively in a local database on your device.
- **No account or login is required** — the app works entirely offline for personal data.
- **Deleting the app** permanently removes all locally stored data from your device.
- Data transmitted to third-party services (AI parsing, crash reporting, advertising) is protected by HTTPS encryption in transit.
- **Future cloud sync**: A future update may introduce an optional cloud backup and sync feature. If and when this feature is added, this Privacy Policy will be updated to describe how your data is stored and protected on our servers, and you will be notified before the feature becomes active. Participation will be opt-in.

---

## 6. Permissions We Request

### Android

| Permission | Reason |
|-----------|--------|
| Internet Access | Connect to AI parsing service and load advertisements |
| Notifications | Send reminders when debts are approaching their due date (requested at runtime on Android 13+) |

### iOS

| Permission | Reason |
|-----------|--------|
| Notifications | Send reminders when debts are approaching their due date |
| App Tracking Transparency (ATT) | Required by Apple before AdMob can serve personalized ads |

---

## 7. Your Privacy Rights

Because all personal financial data is stored locally on your device, you have full control at all times:

- **Access**: Open the app to view all your data at any time.
- **Edit**: Modify any contact, transaction, or debt record directly in the app.
- **Delete**: Delete individual records or uninstall the app to remove all data.
- **Opt out of personalized ads**: Decline ATT permission (iOS), respond to the consent dialog (EEA/UK), or adjust ad settings in your device settings.

**California Residents (CCPA):** We do not sell personal information. You have the right to know what data is collected and to request deletion. Contact us at the email below.

**EEA/UK Residents (GDPR):** You have the right to access, rectify, erase, and restrict processing of personal data. Since financial data is stored only on your device, you can exercise these rights directly within the app. For data processed by third parties (AdMob, Crashlytics, Google Gemini), please refer to their respective policies or contact us.

---

## 8. Children's Privacy

Lendy is not intended for children under the age of 13 (or under 16 in the EEA/UK). We do not knowingly collect personal information from children. If you believe a child has provided information through the app, please contact us so we can take appropriate action.

---

## 9. Data Retention

- **Local device data**: Retained until you delete it within the app or uninstall the app.
- **AI parsing input**: Not retained on our servers or by Google's Gemini API; discarded immediately after processing.
- **Crash reports**: Retained by Firebase Crashlytics per their data retention policy.
- **Ad data**: Retained by Google AdMob per their data retention policy.

---

## 10. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. When we do, we will update the "Last Updated" date at the top of this document. We encourage you to review this policy periodically.

---

## 11. Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy or your data, please contact:

**Truong Phuong Nam**  
Email: phuongnamtruong.it@gmail.com

---

*This Privacy Policy applies to the Lendy app (com.lendy.app) on Android and iOS platforms.*
