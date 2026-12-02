# TutorLedger (课酬记) Privacy Policy — WeChat Mini Program

**Effective Date:** December 2, 2026  
**Last Updated:** December 2, 2026

This policy is for the **WeChat mini program** **TutorLedger** (课酬记). The iPhone app and the Android app have their own policies: [Privacy-Policy.md](Privacy-Policy.md) and [Privacy-Policy-Android.md](Privacy-Policy-Android.md).

The operator of the mini program (“we,” “us,” or “our”) respects your privacy. This Privacy Policy explains how information related to your use of the mini program is handled.

By using the mini program, you acknowledge that you have read and understood this Policy. If you do not agree, please do not use it.

---

## 1. Your ledger stays on your device

TutorLedger is a local tool for recording lessons, packages, and bills. There is no account and no cloud sync of the ledger. We do not keep a copy of your ledger, and we cannot restore it for you.

Students, lessons, bills, packages, and settings are stored in the mini program’s local storage on your device. Lesson notes and void reasons stay on the device. We do not ask for your government ID, payment card, contacts, photos, microphone, camera, or precise location.

---

## 2. What can leave your device

**Export.** If you copy a CSV or JSON backup, or share a file, you choose the destination. That destination’s own policy then applies.

**Usage events.** During normal use, the mini program sends usage events to a server we operate at **https://wzwhyq.com/api/ledger/events**. Each event includes `platform` set to **`miniprogram`**, so these records are separate from iOS events (`platform` = `ios`) and Android events (`platform` = `android`). An event can include an install id and a device id generated inside the mini program, the app version, the screen or action, a student name you entered, subject, amounts, lesson counts, and feedback text you submit. We use this to see which features are used and to read feedback. We do not sell it or use it for advertising. The mini program does **not** include Firebase Analytics or Firebase Crashlytics.

**Calendar.** If you turn on a class or payment reminder, the mini program asks to add an event to the system calendar, with an alarm. The calendar app then handles that event under its own policy. WeChat mini programs cannot show their own background notifications. We do not upload the reminder note beyond the usage event (kind of reminder, student name, whether the calendar write succeeded, and how many minutes before class).

These events are not a backup. We cannot rebuild your ledger from them.

---

## 3. How long we keep usage events

Your ledger remains on your device until you clear it, clear the mini program’s data, or remove the mini program. Usage events are kept while we need them to operate and improve the mini program. Email us if you want us to delete usage events or feedback we can reasonably associate with you. We will respond within a reasonable time, typically within 30 days.

---

## 4. Children

The mini program is for tutors, not for children to sign up. A tutor may enter a minor’s name, subject, and lesson amount, and those fields can appear in a usage event. The rest of that record stays on the tutor’s device unless the tutor exports it.

---

## 5. International processing

Usage events we receive are stored on our server. That server may be outside your country. WeChat’s own processing is described in Tencent’s privacy policy: https://privacy.qq.com/

---

## 6. Changes

We may update this Policy when the mini program or the law changes. The “Last Updated” date will change. Where appropriate, we will also mention it in the mini program.

---

## 7. Contact

Questions about this Privacy Policy:

- **Email:** 735596553@qq.com

---

**Reminder:** Your ledger stays on your device. Export a backup before you change phones. Usage events are not a copy of that ledger, and they are marked `platform=miniprogram`.
