# Namaz Mode (নামাজ মোড) — Android

Kotlin · Jetpack Compose · Material 3 · MVVM · Room · DataStore · AlarmManager · Adhan (prayer times)

## Build & run
1. Install **Android Studio (Koala or newer)** with JDK 17 and Android SDK 34.
2. Open this folder (`File > Open`). Wait for Gradle sync.
3. Connect a phone (USB debugging) or start an emulator, press **Run ▶**.

## APK
- Debug APK: `./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk` (install directly on phone).
- Release APK: Android Studio → `Build > Generate Signed App Bundle / APK > APK`, create a keystore, choose *release*.

## Fonts (Hind Siliguri / Inter)
Download both from Google Fonts, put the .ttf files in `app/src/main/res/font/` (lowercase names, e.g. `hind_siliguri_regular.ttf`),
then in `ui/theme/Theme.kt` replace `FontFamily.Default` with a `FontFamily(Font(R.font.hind_siliguri_regular), ...)`.

## How automation works
- Alarms: one START alarm per enabled prayer (+ optional reminder alarms), one RESTORE alarm, one daily safety alarm.
  Fixed request codes + `FLAG_UPDATE_CURRENT` => no duplicates. Everything is rebuilt by `AutomationScheduler.rescheduleAll()`.
- Rescheduled on: app open, boot, time/timezone/date change, app update, exact-alarm permission change, every alarm firing.
- START: saves current ringer mode → applies Vibration/Silent/DND → logs history → schedules RESTORE.
- RESTORE: restores saved mode, logs result.
- **Policies**
  - Overlapping prayers: one session, end time extended.
  - Phone already quiet (or quieter): skipped, logged "Skipped".
  - User changed sound manually during session: NOT overridden, logged "Partial".
  - Missed alarm/reboot: if still inside the window → started late with the original end time; if past end → restored immediately.
- Home shows "ON" only if scheduling succeeded; "approximate" if exact-alarm permission is missing; blocked/failed states are shown.

## Platform limits
- Android 12+: exact alarms need the *Alarms & reminders* special access (Permission Center opens it).
- Silent and DND modes need Do Not Disturb access (Android rule). Vibration works without it.
- Some phones (Xiaomi, Oppo, Vivo, Samsung) kill background alarms: set battery to *Unrestricted* / allow autostart.
- Islamic Foundation Bangladesh is approximated (Fajr/Isha 18° + Hanafi Asr); use manual adjustments to match the official table.
- Sunset = Maghrib start (Adhan does not expose a separate sunset).

## Android Studio ছাড়া APK (GitHub দিয়ে)
1. github.com এ নতুন repository খুলুন, এই ফোল্ডারের সব ফাইল (লুকানো `.github` সহ) আপলোড করুন।
2. Actions ট্যাব → "Build APK" → কাজ শেষ হলে নিচে Artifacts থেকে `NamazMode-debug-apk` ডাউনলোড করুন।
3. zip খুলে `app-debug.apk` ফোনে পাঠিয়ে ইনস্টল করুন (Unknown sources অনুমতি দিতে হবে)।
