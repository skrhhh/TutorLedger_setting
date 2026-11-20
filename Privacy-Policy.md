# TutorLedger (课酬记) Privacy Policy

**Effective Date:** August 3, 2026  
**Last Updated:** November 20, 2026

The operator of the mobile application **TutorLedger** (课酬记) (“we,” “us,” or “our”) respects your privacy. This Privacy Policy explains how information related to your use of the App is handled.

By using the App, you acknowledge that you have read and understood this Policy. If you do not agree, please do not use the App.

---

## 1. Scope

This Policy applies when you download and use **TutorLedger** through the Apple App Store. It does not apply to third-party websites or services that may host this Policy or that you open yourself (for example GitHub pages, email clients, or the iOS Share Sheet destinations you choose), which are governed by their own policies.

---

## 2. Product Overview and Privacy Design

TutorLedger is a **local-first** tool for individual tutors to record lessons, packages, and tuition-related billing.

In the current version:

- **No account registration or login** with us  
- **No cloud copy of your ledger.** Students, lessons, bills, and packages are not synced to a TutorLedger account, and we cannot restore that ledger for you  
- **No advertising SDKs** and no in-app purchases  
- **No iCloud / CloudKit sync** of App content

Your ledger stays **on your device**. The App does send limited usage and diagnostic information to us and to Google Firebase, as described in Section 4. That information is not a backup of your ledger.

---

## 3. Information Stored on Your Device

To provide the App’s features, the following categories of information may be stored **locally** on your device (for example via SwiftData / UserDefaults):

- Student profiles you enter (e.g. name/nickname, grade, subjects, billing mode, unit rates, package hours, notes, next lesson time)  
- Lesson records (date/time, duration, subject, rate snapshot, amount, lesson type, billing status, notes, void reasons)  
- Bills and payment marks you create (period, totals, status, payment method, paid time, notes)  
- Package purchase / deduction history  
- App preferences (default lesson duration, duration shortcuts, currency symbol, onboarding completion, last export time)

The full ledger does not leave your device except as described in Section 4. Lesson notes and void reasons are stored only on your device and are not included in the diagnostics described below.

We do **not** require your government ID, payment card number, contacts, photos, microphone, camera, or precise location to use the App.

---

## 4. When Data May Leave Your Device

### 4.1 User-initiated export / share

If you use **Export / Share CSV** (or share a bill CSV), the App creates a file on your device and opens the system **Share Sheet**. You choose the destination (Files, Mail, Messages, AirDrop, third-party apps, etc.). That destination’s privacy practices then apply. We do not operate those destinations.

### 4.2 Device backups

If you enable Apple device backups (including iCloud Backup), App data stored on the device may be included in backups under **Apple’s** policies. That is a system backup of your device, not a TutorLedger cloud account operated by us.

### 4.3 Opening legal / support links

If you open Privacy Policy, Terms of Service, or Support links from the App, your device may use the network to load those pages in Safari or another browser. Hosting providers (e.g. GitHub) may process standard technical logs under their own policies.

### 4.4 Usage diagnostics sent to us

When the App is used normally, it sends usage events to a server we operate at **https://wzwhyq.com**. We use these events to see which features are used and to read feedback you choose to submit. We do not use them for advertising, and we do not sell them.

An event can include:

- An Apple-provided device identifier for this developer, used to tell one device from another. It can stay the same across reinstalls while at least one of our apps remains on the device  
- An installation identifier created by the App and stored on the device  
- App version, event time, screen name, and whether the App is showing demo data  
- For actions you take: the student name you entered, billing mode, grade, subjects, unit price, package hours, lesson subject, lesson type, duration, amount, whether a lesson was marked paid immediately, bill period, bill status, lesson count, and payment method  
- Reminder settings you save (type, lead time, and whether the event was added to Reminders)  
- The text you submit in **Feedback**, up to 500 characters  

We do **not** send lesson notes, bill notes, or void reasons in these events. Sending an event does not upload your database, and we cannot rebuild your ledger from it.

### 4.5 Firebase Analytics and Crashlytics

The App also uses **Google Firebase Analytics** and **Firebase Crashlytics**, provided by Google.

- Analytics receives the same kinds of usage events described in Section 4.4. Text in an event parameter is limited to 100 characters; longer feedback is split into pieces so it can be read back together, up to 500 characters.  
- Crashlytics receives crash and error reports, the app version, and a short context label for the action that failed (for example, exporting from the home screen). It does not receive your ledger.

Google’s privacy policy is at https://policies.google.com/privacy. Firebase’s privacy information is at https://firebase.google.com/support/privacy.

### 4.6 System network prompts (China region devices)

On some devices sold in mainland China, iOS may show a system dialog about **wireless data** use. That dialog is a system control. The App uses the network for the diagnostics in Sections 4.4 and 4.5, and when you open a legal or support link.

---

## 5. How Information Is Used

Information stored by the App on your device is used only to:

1. Provide lesson logging, student management, billing, package tracking, and statistics  
2. Remember your preferences (duration defaults, currency symbol, onboarding)  
3. Generate CSV files when you choose to export or share  
4. Understand which features are used, diagnose crashes, and read feedback you submit  
5. Comply with law where applicable  

We **do not sell** your personal information. We **do not** use your student or billing content for advertising.

---

## 6. Third-Party Services

### 6.1 Apple

The App is distributed through the **Apple App Store**. Apple may process information related to download and distribution under Apple’s Privacy Policy: https://www.apple.com/legal/privacy/

The current version does **not** offer in-app purchases.

### 6.2 Diagnostics

We do **not** integrate advertising SDKs such as Google AdMob.

We do integrate **Firebase Analytics** and **Firebase Crashlytics**, and we operate the usage-event endpoint at **https://wzwhyq.com**, as described in Section 4. Access to the usage records on our server is limited to us.

---

## 7. Storage, Security, and Retention

- **Local storage:** Your ledger remains on your device until you delete it in the App, clear App data, or uninstall the App (subject to iOS backup behavior).  
- **Usage records:** Events described in Section 4 are kept on our server and by Google for as long as we need them to understand app usage, diagnose problems, and handle feedback. We delete them when they are no longer needed, or sooner if you ask us to delete records we can reasonably associate with your request.  
- **Security:** Keep your device locked and up to date. Anyone with unlocked access to your device may access App content. We restrict access to the usage records stored on our server.  
- **Backup responsibility:** We strongly recommend regular CSV export before changing phones or resetting a device. We are not responsible for loss caused by device failure, OS updates, accidental deletion, or missing backups, except as required by law. Usage events are not a backup, and we cannot restore your ledger from them.

---

## 8. Children

We do not offer the App directly to children, and we do not ask children to create an account. A tutor may enter a minor’s name, subject, and lesson amount. Those fields can be included in a usage event described in Section 4. The rest of that minor’s record stays on the tutor’s device unless the tutor exports or backs it up.

If you believe we have received personal information about a child through our contact email that should be deleted, contact us and we will assist promptly.

---

## 9. Your Rights and Choices

Depending on your location, you may have rights regarding personal data. For TutorLedger’s current architecture:

- Your ledger is under **your device control**. You can edit or delete students, lessons, and bills in the App, export CSV, or uninstall the App.  
- We do not keep a cloud copy of your lesson ledger.  
- To ask us to delete usage events or feedback we can reasonably associate with you, email us below. We will respond within a reasonable time (typically within 30 days).

---

## 10. International Transfers

Your ledger is not uploaded to us as a database. Usage events in Section 4.4 are stored on a server we operate. Firebase Analytics and Crashlytics may process diagnostic data in the United States and other countries where Google operates. If you open hosted legal pages or share exported files, those third parties may process data under their own rules and locations.

---

## 11. Changes to This Policy

We may update this Policy when the App’s features or legal requirements change. Material changes will be indicated by updating the “Last Updated” date and, where appropriate, by notice in the App or App Store release notes. Continued use after the update means you acknowledge the revised Policy, except where law requires separate consent.

---

## 12. Contact Us

Questions about this Privacy Policy:

- **Email:** 735596553@qq.com  

---

**Reminder:** Your tutoring ledger stays on your device. Protect your device and export backups regularly. Usage events described above are not a copy of that ledger.
