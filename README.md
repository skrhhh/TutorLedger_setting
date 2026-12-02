# TutorLedger_setting

Legal and support documents for the **TutorLedger** (课酬记) iOS app — App Store metadata and in-app links.

| Document | File |
|----------|------|
| Privacy Policy (iOS) | [Privacy-Policy.md](Privacy-Policy.md) |
| Terms of Service (iOS) | [Terms-of-Service.md](Terms-of-Service.md) |
| Privacy Policy (Android) | [Privacy-Policy-Android.md](Privacy-Policy-Android.md) |
| Terms of Service (Android) | [Terms-of-Service-Android.md](Terms-of-Service-Android.md) |
| Privacy Policy (WeChat mini program) | [Privacy-Policy-Miniprogram.md](Privacy-Policy-Miniprogram.md) |
| Terms of Service (WeChat mini program) | [Terms-of-Service-Miniprogram.md](Terms-of-Service-Miniprogram.md) |
| Support | [Support.md](Support.md) |

## Public URLs (for App Store Connect)

After this repo is published to GitHub `main` as `skrhhh/TutorLedger_setting`, use:

| Field | URL |
|-------|-----|
| **Privacy Policy URL** | `https://github.com/skrhhh/TutorLedger_setting/blob/main/Privacy-Policy.md` |
| **Terms of Use (EULA)** | `https://github.com/skrhhh/TutorLedger_setting/blob/main/Terms-of-Service.md` |
| **Support URL** | `https://github.com/skrhhh/TutorLedger_setting/blob/main/Support.md` |
| **Android Privacy Policy URL** | `https://github.com/skrhhh/TutorLedger_setting/blob/main/Privacy-Policy-Android.md` |
| **Android Terms of Use** | `https://github.com/skrhhh/TutorLedger_setting/blob/main/Terms-of-Service-Android.md` |
| **Mini Program Privacy Policy URL** | `https://github.com/skrhhh/TutorLedger_setting/blob/main/Privacy-Policy-Miniprogram.md` |
| **Mini Program Terms of Use** | `https://github.com/skrhhh/TutorLedger_setting/blob/main/Terms-of-Service-Miniprogram.md` |

Also put functional Privacy / Terms links in the App Description (or custom EULA field) as needed for App Store compliance.

## App identity

| Field | Value |
|-------|-------|
| App Store name (EN) | TutorLedger |
| App Store name (ZH) | 课酬记 |
| Bundle ID (iOS) | `com.Davy.TutorLedger` |
| Application ID (Android) | `com.wzwhyq.tutorledger` |
| Category | Productivity |
| Contact | 735596553@qq.com |

## App Store Connect – Privacy Nutrition Labels (current version)

Because the App does **not** transmit user content to our servers and has **no** ad/analytics SDKs:

| Question | Suggested answer |
|----------|------------------|
| Data Collection | **Data Not Collected** (developer does not collect data off-device) |
| Tracking | **No** |
| Third-party advertising | **No** |

> If you later add iCloud sync, analytics, ads, or accounts, update Privacy Policy, Support, and App Store privacy answers before release.

## In-app links

Settings → Legal / Support section opens the same URLs.

## Publish checklist

1. Create GitHub repo `TutorLedger_setting` (public) under `skrhhh`
2. Push these four files to `main`
3. Paste URLs into App Store Connect → App Information
4. Confirm links open in Safari without login wall for reviewers

## Last updated

August 3, 2026 — initial local-first release docs (no ads / no IAP / no CloudKit)
