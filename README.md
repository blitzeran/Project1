# Birthday Reminders (Android)

A small native Android app for manually saving names and birthday dates. It schedules **silent notifications at 9:00 AM** seven days before, one day before, and on the birthday. Dates repeat annually, entries are stored locally on the phone, and reminders are restored after reboot.

## Build the APK
1. Install Android Studio (current stable) on a computer.
2. Open this `BirthdayReminders` folder in Android Studio.
3. Let Gradle sync and install the requested Android SDK 35 if prompted.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. The debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.
6. Transfer it to the Android phone and install it. Android may ask you to allow notifications; allow them for reminders to appear.

## Notes
- The app uses local notifications, not a ringing alarm. They are silent and scheduled for 9:00 AM in the phone's local time.
- Android battery-management settings can delay background alarms on some devices. Allowing the app to run in the background improves reliability.
- Birthday dates are stored locally; there is no account or cloud sync.
