# UltraEndurance

**By Captain TurkishCanadian**
*Based on many Android battery saver apps*

UltraEndurance stretches your battery by keeping apps quiet while the screen is off or on. You choose a whitelist; everything else has its wakelocks, jobs, syncs and service starts held back, while the apps you pick still receive their messages. A built-in Doze engine, a two-stage Low Battery Mode, an app freezer and GMS Doze work together to turn hours of standby into days.

No ads, no accounts, no tracking — everything runs on your device.

## Features

- **Whitelist-based quieting** — you pick the apps that behave normally. Every other app has its wakelocks, jobs, syncs and service starts held back, on screen-off and screen-on alike.
- **Built-in Doze engine** — its own Doze implementation, independent of the stock one.
- **Two-stage Low Battery Mode** — two stages, each engaging at a battery level you set. Each stage can apply extras such as:
  - Screen brightness
  - Auto-sync off
  - Bluetooth off
  - Vibrate on touch off
  - Force dark mode (optional)
  - Android Battery Saver (optional)
- **App freezer** — freeze apps you rarely use so they consume nothing until you defrost them.
- **GMS Doze** — applies Doze to Google Play services to cut its background drain.
- **Root + LSPosed powered** — deep system-level control that a normal app can't get.

## Screenshots

![Main screen](screenshots/01_main_screen.png)

![Endurance Mode and whitelist](screenshots/02_endurance_mode_whitelist.png)

![Doze engine](screenshots/03_doze_engine.png)

![Wakelock and alarm rules](screenshots/04_wakelock_rules.png)

![Low Battery Mode](screenshots/05_low_battery_stage2.png)

## Requirements

- A **rooted** Android device
- **LSPosed or Vector** installed and working (the module hooks the Android system framework)
- The APK declares a minimum of API 16 and targets API 35; it is developed and field-tested on modern Android (Android 15) with LSPosed/Vector

> UltraEndurance is a root tool. It makes system-level changes. Back up your device before installing, and use it at your own risk.

## Installation

1. Download `UltraEndurance_v2.5.44.apk` from the **Releases** page.
2. Install the APK.
3. Open **LSPosed (or Vector) → Modules**, find **UltraEndurance** and enable it. Keep the recommended scope (system framework).
4. **Reboot** the device.
5. Open the UltraEndurance app and grant what it asks for (root access and the permissions it requests).
6. Build your **whitelist** — add every app whose notifications and messages must always get through (your messaging apps first).

## Configuration overview

- **Whitelist** — the core of the app. Whitelisted apps behave normally and keep receiving messages. Everything not on the list is kept quiet. If an app's notifications matter to you, whitelist it.
- **Low Battery Mode** — two stages. Set the battery level at which each stage engages, and choose which extras each stage applies (brightness, auto-sync, Bluetooth, vibrate on touch, force dark mode, Android Battery Saver). Extras are applied while a stage is active and are restored when the stage disengages.
- **App freezer** — freeze apps you don't use so they sit completely idle; defrost them when you need them.
- **GMS Doze** — turn it on to apply Doze to Google Play services.

## FAQ

**Is it free? Are there ads or tracking?**
No ads, no accounts, no tracking. Everything runs on your device.

**Does it need root?**
Yes — root with LSPosed/Vector is required. There is no non-root mode.

**Will I still get my messages?**
Apps on your whitelist behave normally and still receive their messages. Everything else is kept quiet — that's the point of the app. If something important goes quiet, add it to the whitelist.

**How does the Force dark mode option behave?**
If you enable the Force dark mode extra for a stage, dark mode is applied while that stage is active, and it turns back off when the stage disengages (when the battery rises back above the stage's level). Unticking the option stops it from being applied on future stage engagements.

**Does GMS Doze break Google Play services?**
GMS Doze applies standard Doze behaviour to Google Play services to reduce its background activity. It does not remove or freeze Play services.

**Can I back up my settings?**
Yes — the app includes backup & restore for its configuration, so you can save your whitelist and settings and restore them later.

## Reporting bugs

Logs help more than anything. If something misbehaves, please open an issue (use the bug report template) and include:

- Your device model
- Android version
- LSPosed/Vector version
- The battery level when it happened
- What happened, and what you expected instead
- A log export (for example from Vector/LSPosed) covering the time it happened — note the clock time in your report

The more of the above you include, the faster it can be looked at. Reports from devices other than the developer's own are especially valuable — one test phone can't prove a universal app.

## Contact

**Contact & Donations:** Ultraenduranceapp@gmail.com
Questions or bug reports — logs help more than anything.

---

*UltraEndurance — By Captain TurkishCanadian*
