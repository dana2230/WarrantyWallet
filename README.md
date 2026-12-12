# Warranty Wallet — CS526 lab-style revision
Open this folder in Android Studio. JDK 17, SDK 35, AGP 8.7.3 / Gradle 8.9. Gradle wrapper not included. Use Android Studio Gradle sync.
Four XML layouts and four independent android.app.Activity classes. SQLite uses openOrCreateDatabase, rawQuery, Cursor and ContentValues (Lab 9 style). New database WalletDB does not import old records.
Reminder check is manual from Home while app is open; it runs a simple Service and sends a broadcast. Notifications require permission; tap Check again after granting it. No scheduled reminders while app is closed. Receipt selection uses ACTION_OPEN_DOCUMENT and persisted URI permission; dates use LocalDate; these and notification APIs and Service are additional Android concepts not verified in supplied labs. No AsyncTask or SharedPreferences needed.
Test: add a warranty, search/filter, open details, edit, share, delete, reopen and confirm persistence. Enable reminder for a date within 30 days and tap Check. Choose receipt and reopen record.
Not built or emulator-tested in this environment.

No external app libraries or Kotlin dependencies are declared. Android Gradle Plugin may itself use Kotlin internally as build tooling.
