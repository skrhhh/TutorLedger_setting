# Support – TutorLedger (课酬记)

Last updated: 2026-11-20

Thank you for using **TutorLedger** (课酬记). This page provides official support information to help you install, use, and troubleshoot the App.

## Contact

- Email: 735596553@qq.com
- Languages: English, Chinese (Simplified/Traditional)
- Support hours: Mon–Fri, 9:00–18:00 (UTC+8)
- Typical response time: 1–3 business days

## App Information

- App name: TutorLedger / 课酬记
- Platforms: iOS / iPadOS, Android, and WeChat mini program
- Minimum OS: iOS 17.0+; Android 8.0+
- Bundle ID (iOS): `com.Davy.TutorLedger`
- Application ID (Android): `com.wzwhyq.tutorledger`
- No account registration is required
- Your ledger is stored **on your device** (SwiftData). The current version has **no iCloud sync** and no account. We cannot restore the ledger for you
- The iOS app sends limited usage events to our server at https://wzwhyq.com (`platform` = `ios`) and uses Firebase Analytics and Crashlytics. The Android app sends the same kind of events with `platform` = `android` and does not include Firebase. The WeChat mini program sends the same kind of events with `platform` = `miniprogram` and does not include Firebase. Details are in the platform Privacy Policy. There are no advertising SDKs
- No in-app purchases in the current version
- Languages: Simplified Chinese, Traditional Chinese, English (follows system language)

## Getting Started

1. Install from the App Store and open **课酬记 / TutorLedger**.
2. Complete the short onboarding (optional to skip).
3. Add a student (billing mode: prepaid package / pay after class / pay per session).
4. Tap **Log lesson** after class — rate and defaults fill in automatically.
5. Use **Bills** to generate summaries for pending postpaid lessons, mark sent/paid, and share CSV if needed.
6. Use **Stats** for monthly overview; use **Settings** for duration defaults, currency symbol, and full CSV export.

## Tips

- **Prepaid students:** buy/renew package hours, then logging a lesson deducts one session (except complimentary lessons).
- **Postpaid students:** lessons stay pending until you generate a bill.
- **Backup:** export CSV regularly (Settings → Export / Share CSV), especially before changing phones.
- Currency symbol is cosmetic for display (e.g. ¥, $, HK$); amounts are stored as integer cents locally.

## Troubleshooting

- **Data looks empty after reinstall:** Local data is removed with the App unless restored from an iOS/iCloud **device backup**. We cannot restore your ledger from our servers (we do not store it). Use CSV export for portable backups.
- **Export / Share does nothing:** Cancel and try again; ensure at least one share destination (Files, Mail, etc.) is available. On China-region devices, allow wireless data if the system blocks opening share destinations that need network.
- **Wrong language UI:** Change the device language in iOS Settings, or set a per-app language under **Settings → TutorLedger / 课酬记**.
- **Package hours incorrect:** Check package history on the student detail page; voided lessons may return hours when applicable.
- **Cannot edit a lesson:** Lessons that are billed or paid may be locked; cancel the bill or adjust status per in-app rules.
- **Crashes or freezes:** Update to the latest App Store version; restart the device. If it persists, email us with device model, iOS version, and steps to reproduce.

## Data & Privacy

- Student, lesson, bill, and package records stay on your device.
- CSV files leave the device only when **you** share them.
- Privacy Policy (iOS): https://github.com/skrhhh/TutorLedger_setting/blob/main/Privacy-Policy.md
- Terms of Service (iOS): https://github.com/skrhhh/TutorLedger_setting/blob/main/Terms-of-Service.md
- Privacy Policy (Android): https://github.com/skrhhh/TutorLedger_setting/blob/main/Privacy-Policy-Android.md
- Terms of Service (Android): https://github.com/skrhhh/TutorLedger_setting/blob/main/Terms-of-Service-Android.md
- Privacy Policy (WeChat mini program): https://github.com/skrhhh/TutorLedger_setting/blob/main/Privacy-Policy-Miniprogram.md
- Terms of Service (WeChat mini program): https://github.com/skrhhh/TutorLedger_setting/blob/main/Terms-of-Service-Miniprogram.md

## Refunds & Billing

- The current version does **not** sell in-app purchases or subscriptions.
- For App Store purchase/refund questions about the app download itself, contact **Apple Support**.

## Legal

- The App is provided “as is” and “as available.” Your use is governed by the Terms of Service and Privacy Policy linked above.
- Summaries in the App are for your personal record-keeping and are not audited financial statements issued by us.

If you need further assistance, please email **735596553@qq.com** with as much detail as possible (screenshots, steps to reproduce, device model, and iOS version).
