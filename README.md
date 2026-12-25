# ThreadStock

ThreadStock is an offline-first Android shop-management app for thread, yarn,
embroidery, tailoring, and sewing-supply businesses. It combines inventory,
cash and credit sales, customers and suppliers, receipts, reports, backups,
staff access, and optional online synchronization in an Android WebView.

The Android project is located in [`ThreadStock/`](ThreadStock/). The complete
user interface and application logic are in the single asset file
`ThreadStock/app/src/main/assets/index.html`; Java/Kotlin is not used for the
screen logic. Android Java code adds native capabilities that the web interface
cannot provide directly.

## Features

### Inventory

- Create products with names, categories, colours, shade codes, and variants
- Track selling price and purchase/stock cost
- Record incoming stock
- View low-stock items and reorder suggestions
- Change prices or stock values in bulk
- Keep price history and stock adjustments

### Sales

- Record cash, credit/udhaar, and online sales
- Use Pakistani payment methods including bank transfer, JazzCash, Easypaisa,
  NayaPay, and SadaPay
- Select a bank or enter the relevant account/wallet number
- Filter and review sales
- Handle returns and exchanges
- Track an employee or staff member against a transaction

### Customers and credit

- Maintain customer names and contact details
- Calculate customer balances from sales, payments, discounts, and returns
- Set credit due dates and overdue status
- Record payments received from customers
- View customer ledgers and payment history

### Suppliers and purchasing

- Maintain supplier records
- Record supplier purchases as paid or credit
- Track outstanding supplier balances
- Record supplier payments
- Use recent purchase prices to support restocking decisions

### Receipts and reports

- Generate professional receipts/invoices
- Customize shop name, logo, address, phone number, currency, header,
  footer, invoice prefix, and thank-you text
- Print receipts or save them as PDF/image files
- Share receipt files through Android apps
- Review daily and monthly sales
- Review cash, credit, online, expense, and profit totals

### Security and access

- Protect owner access with a PIN
- Create staff PINs with restricted access
- Optionally unlock with strong biometric authentication
- Keep reports, expenses, suppliers, prices, and settings owner-only

### Languages and appearance

- English and Urdu interface text
- Right-to-left layout support
- Light and dark themes
- Adjustable large-text mode for counter use

## Architecture

```text
ThreadStock/
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/
│       │   ├── index.html        # UI, state, and business logic
│       │   └── fonts/            # Offline fonts
│       ├── java/com/threadstock/app/
│       │   ├── MainActivity.java # WebView and native Android bridge
│       │   ├── Notifier.java     # Notifications and morning alarms
│       │   └── ReminderReceiver.java
│       └── res/                  # Icons, strings, themes, and file paths
├── keystore/
│   └── threadstock-release.jks
├── play-store/
│   ├── icon-512.png
│   ├── feature-graphic-1024x500.png
│   ├── screenshots/
│   ├── listing.txt
│   └── privacy-policy.html
├── build.gradle
├── settings.gradle
├── keystore.properties
├── HOW-TO-GET-THE-APK.txt
└── PLAY-STORE-GUIDE.txt
```

`MainActivity` loads `index.html` through Android's local asset loader. The
JavaScript bridge exposes only selected native operations:

- Save files to `Downloads/ThreadStock`
- Open the Android print dialog
- Share files through the Android share sheet
- Read a strong biometric authentication result
- Request notification permission
- Show notifications and schedule morning reminders
- Update Android system-bar colours

## Data and offline storage

Most application data is stored on the device, and the app remains usable
without internet access. The app is offline-first:

- Local records cover products, variants, sales, returns, customers, payments,
  suppliers, purchases, supplier payments, expenses, price history,
  adjustments, users, settings, and shop metadata.
- The WebView can queue changes and synchronize them later.
- Backups replace/restore the complete app dataset and are exported as files
  chosen by the user.
- Android backup is disabled in the manifest; use the app's backup and restore
  feature instead.

The app can also connect to a Supabase project for optional multi-device
offline-first synchronization. Configuration is entered from the app. The
integration uses the Supabase REST API directly, queues pending changes, pulls
updates from the server, and merges records by shop.

The checked-in Play Store listing currently states that the app has no account,
server, analytics, or advertising. Optional synchronization may change this
data-safety answer; review the actual Supabase configuration and Google Play
data-safety form before publishing.

## Requirements

- Android 10 or newer (`minSdk 29`)
- Android SDK 36
- Java 17
- Gradle 8.13
- Android Studio or the Gradle/Android SDK command-line tools

The checked-in app configuration is:

| Setting | Value |
| --- | --- |
| Package name | `com.threadstock.app` |
| Version code | `3` |
| Version name | `1.2` |
| Target SDK | `36` |
| Compile SDK | `36` |
| Minimum SDK | `29` |

The package name cannot change after the app is first uploaded to Google Play.

## Build locally

Open `ThreadStock/` as an Android project and run:

```bash
cd ThreadStock
gradle assembleDebug --no-daemon
```

The debug APK is created at:

```text
ThreadStock/app/build/outputs/apk/debug/app-debug.apk
```

To build release outputs:

```bash
cd ThreadStock
gradle assembleRelease bundleRelease --no-daemon
```

Generated outputs:

```text
app/build/outputs/apk/release/app-release.apk
app/build/outputs/bundle/release/app-release.aab
```

Release builds use the signing configuration in `keystore.properties` and
`keystore/threadstock-release.jks`.

## GitHub Actions build

The repository workflow at [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml)
finds the nested Gradle project and builds `assembleDebug`. The resulting artifact
is named `ThreadShop-APK` and contains `app-debug.apk`.

The checked-in signed release workflow template is
[`ThreadStock/build-apk.yml.txt`](ThreadStock/build-apk.yml.txt). It builds
`assembleRelease` and `bundleRelease`, and uploads:

- `ThreadStock-APK` with `app-release.apk`
- `ThreadStock-PlayStore-AAB` with `app-release.aab`

To use the signed workflow template, copy it to
`.github/workflows/build-apk.yml` or create that workflow file with the template
contents.

## Signing and release key security

**This repository contains a signing key and the key passwords.**

- Keep this repository private.
- Keep a secure copy of `ThreadStock/keystore/` and
  `ThreadStock/keystore.properties`.
- Never publish the signing key or passwords in public releases or public
  documentation.
- Losing the key prevents in-place updates to an app signed by that key.
- If Google Play App Signing is enabled, the Play Store app signing key is
  separate from the upload key included in this project.

For a public repository, remove the committed key and passwords, configure
GitHub Actions secrets, and change `app/build.gradle` to obtain signing values
from those secrets.

## Installing an APK

1. Build or download `app-release.apk`.
2. Transfer it to the Android phone.
3. Open it through Files, WhatsApp, Google Drive, or another trusted app.
4. Approve “Install unknown apps” for the app used to open the APK.
5. Install and open ThreadStock.

Debug APKs and earlier signed test APKs may use different signing keys. Back up
app data before uninstalling an old test installation.

## Google Play

The [`ThreadStock/play-store/`](ThreadStock/play-store/) folder contains:

- Store icon
- Feature graphic
- Seven phone screenshots
- English and Urdu listing text
- A privacy policy HTML page

Use the detailed [`ThreadStock/PLAY-STORE-GUIDE.txt`](ThreadStock/PLAY-STORE-GUIDE.txt)
for the Play Console process. The privacy policy must be published on a public
URL and should point to a real contact email before submission.

Before publishing, verify the Play Console answers against the final app:

- Data collection and sharing
- Optional Supabase synchronization
- Notification access
- Biometric authentication
- Backup behavior
- Account and deletion information
- Target audience and content rating

## Android permissions

The manifest requests:

- `INTERNET` for optional Supabase synchronization
- `USE_BIOMETRIC` for fingerprint unlock
- `VIBRATE` for device feedback
- `POST_NOTIFICATIONS` for Android 13+ alerts
- `RECEIVE_BOOT_COMPLETED` to reschedule reminders after a restart

The app does not require camera, location, contacts, SMS, storage, or phone
permissions. Downloads and shared backups use Android's media/share APIs and a
cache file provider.

## Backup and restore

Use **More -> Backup and Restore** in the app to:

- Create a backup
- Save a backup to the phone
- Share a backup to Google Drive or another app
- Restore a backup file
- Erase all local data

Always create and store a backup before changing devices, uninstalling the app,
replacing local data, or restoring from a different device.

## Troubleshooting

### Build cannot find Gradle

Install Gradle 8.13 or use Android Studio's Gradle wrapper/system integration.
Run Gradle from inside `ThreadStock/`.

### Android SDK 36 is missing

Install the Android 36 SDK and build tools through Android Studio's SDK
Manager, then retry the build.

### GitHub build does not start

Confirm `.github/workflows/build-apk.yml` exists in the repository. GitHub Actions
does not discover the nested `build-apk.yml.txt` template automatically.

### GitHub build has a signing error

Check that `keystore.properties` contains a valid `storeFile` path relative to
`ThreadStock/`, and confirm that the JKS password and aliases are correct.

### Android refuses to update an older APK

Uninstalling or replacing a signed APK requires matching signing keys. Back up
first, then install or publish with the intended key.
