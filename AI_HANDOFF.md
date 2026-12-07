# Rakkez (ركّز) — AI handoff

This file is the whole brief. It is self-contained: you do not need any other document, and you
should not ask the owner for one.

You are changing **Rakkez**, an Android app owned by Ahmed Khereba (GitHub `Khereba1`). He works
only from an Android phone in Termux: no computer, no Android Studio, no coding background. He
cannot compile, run or debug anything locally. He pushes to GitHub and GitHub Actions builds the
APK. Every change you send ships blind, so be conservative, re-read the invariants below before
writing code, and say honestly what you did not verify.

## 1. The app

- **Name:** Rakkez (ركّز) · **version 3.0** (`versionCode 29`)
- **applicationId:** `com.khereba1.rakkez` · **source namespace:** `com.khereba1.app`
- **SDK:** minSdk 29, targetSdk 34, compileSdk 35
- **Languages:** Arabic (Egyptian wording) + English, in-app switch (system / ar / en), RTL
- **Permissions:** POST_NOTIFICATIONS, VIBRATE, USE_EXACT_ALARM, SCHEDULE_EXACT_ALARM, WAKE_LOCK,
  FOREGROUND_SERVICE, FOREGROUND_SERVICE_SPECIAL_USE, RECORD_AUDIO, READ_MEDIA_IMAGES,
  READ_MEDIA_VIDEO, READ_EXTERNAL_STORAGE. **No INTERNET.**
- **allowBackup:** true

An offline productivity app built around focus. It has grown past "pomodoro timer" and is now five
things in one app:

- **مهام (tasks):** a to-do list, plus two trackers: habits (build for 21 days / quit for 90, a
  today-only tick, relapse, missed-day prompts, a 9pm reminder) and courses (new-first, with a
  finished section).
- **تركيز (focus):** a Pomodoro timer with presets (15/25/45) and custom lengths, a "parking lot"
  for distracting thoughts, daily focus total + goal + a 7-day chart. After every session a dialog
  asks whether to continue a few more minutes (+5/+10/+15/+20 or any number), take a break, or stop.
- **مفكرة (notes):** a quick-capture notebook — text, links, photos, video, audio, files — with an
  Inbox, collections, automatic type filters, search, pin/archive, grouping, and a viewer with
  pinch zoom and a video player.
- **حسابات (ledger):** generic tables (columns of text, numbers, calculated sums and A×B), summary
  lines, batches you can settle and close, copy-as-text.
- **Widgets:** tasks widget (4x3), focus widget (2x2 with a live chronometer), and a quick-capture
  notes widget.

Everything is local: JSON in SharedPreferences and files in `filesDir`. No account, no sync, no
network.

## 2. Stack and versions

Kotlin + Jetpack Compose Material 3, single module `app`.

| Piece | Version |
| --- | --- |
| Gradle | 8.10.2 (installed by the workflow, there is no wrapper in the repo) |
| AGP | 8.7.3 |
| Kotlin | 2.0.21 |
| JDK | 17 |
| Compose BOM | 2024.10.01 |

**You may change the stack, the libraries, the minSdk and the targetSdk** when the app needs it —
a smaller or faster APK, a better library, a newer API level. The table above is a starting point,
not a requirement. Two rules:

1. Every version you pick must actually exist in the repository it comes from. Check it; never
   guess a version number. A wrong version is a failed build the owner cannot debug.
2. If you change a version or a library, say so in your answer, with the reason.

What "professional" means to this owner: a real designed interface (this app has its own "ink and
saffron" look — amber for focus, mint for break — keep it), a small APK, fast start, Arabic and
English both done properly, and no permission the app does not need.

## 3. Files (`app/src/main/java/com/khereba1/app`)

- `App.kt` — Application, the `Foreground` flag, `AppLog` (writes `filesDir/app.log`),
  `LocaleHelper`, and the helpers `tr`, `dateLocale`, `fmtMinutes`.
- `Model.kt` — `Task`, `FocusSession`, `Idea`, `Settings`, `dayStart`, and `Store` (all persistence
  is JSON inside SharedPreferences; there is no database).
- `Engine.kt` — the timer state machine: `TimerState`, `Engine` (phases PH_IDLE/FOCUS/SHORT/LONG/
  ASK), `TimerReceiver` (exact alarms), `Alerts` (channels, notification, in-app sound and
  vibration). Time is stored as an absolute `endAt` so it survives process death.
- `FocusService.kt` — foreground service (type specialUse) with the permanent countdown
  notification; it also ends the period itself with a wake lock.
- `Widgets.kt` — `Widgets` (RemoteViews builders), `TasksWidget`, `FocusWidget`.
- `MainViewModel.kt` — the UI state: tasks, sessions, ideas, settings, timer; a 500 ms ticker that
  only runs while the activity is started.
- `MainActivity.kt` — activity: language wrap, notification permission, widget deep links
  (extras `tab` / `add`), `AppRoot`, bottom navigation, the ask dialog host.
- `Theme.kt` — colours and typography, light and dark.
- `UiParts.kt` — the shared pieces: hand-drawn checkbox and play button, `Pill`, `Stepper`, `DotRing`.
- `RkIcons.kt` — `RkIc`, the app's own drawn icons (there is no icon library).
- `TasksScreen.kt` — the tasks tab with its sub-tabs (tasks / habits / courses).
- `Trackers.kt` / `TrackersScreen.kt` — habits and courses: models, reminder receiver, screens.
- `FocusScreen.kt` — the focus tab: timer face, presets, the ask dialog, the parking lot.
- `TodayScreen.kt` — the daily summary overlay (total, goal, 7-day chart).
- `NotesModel.kt` / `NotesMedia.kt` / `NotesScreen.kt` / `NotesSheet.kt` / `NoteViewer.kt` /
  `NotesWidget.kt` — the notebook: models and store (`notes.json` + `files/media`), recording and
  media, the list and editor, the add sheet, the in-app viewer, the capture widget.
- `LedgerModel.kt` / `LedgerScreens.kt` — the ledger: models, calculation, store (`files/ledger.json`)
  and its screens.
- `SettingsScreen.kt` — settings, theme, alert sound, language, backup/restore UI.
- `Backup.kt` — selective backup to a zip in `Download/Rakkez/backups` through MediaStore, restore
  through the file picker, optional daily auto-backup.
- `ShareReceiver.kt` — share target that saves into the Inbox without opening the app.

Resources: `res/layout/widget_*.xml`, `res/xml/widget_*_info.xml`, `res/raw` (alert sounds),
`values/strings.xml` + `values-ar/strings.xml` (every string must exist in both).

## 4. Invariants — do not break these

1. **No network.** No INTERNET permission, no analytics, no remote logging.
2. **Never keep a countdown in memory only.** Persist `endAt` and call `Engine.sync(context)` (it is
   idempotent) from the UI, the receiver and the widgets. Losing a session because the process died
   is the bug this design exists to prevent.
3. **Do not add an icon library, Room, ksp or kapt, or experimental Compose APIs.** Icons are drawn
   in `RkIcons.kt`; persistence is JSON.
4. **Western digits only.** Format numbers as strings and pass them with `%1$s`, never `%d`, which
   renders Arabic-Indic digits in the `ar` locale.
5. **Alert sound and channel rules:** focus/break end uses USAGE_ALARM (audible on silent) on its own
   channel per sound; the habit reminder uses USAGE_NOTIFICATION. The running-session notification
   is IMPORTANCE_DEFAULT with no sound so it does not land in the silent section.
6. Every new string goes into `values/strings.xml` **and** `values-ar/strings.xml`.
7. Never name a function `setX`/`getX` when a property `X` exists — the JVM signature clash fails
   the build.
8. `lint { checkReleaseBuilds = false }` is in `app/build.gradle.kts` on purpose, so lint cannot fail
   a release build.
9. Bump `versionCode` (+1) and `versionName` in `app/build.gradle.kts` with every functional change.
10. Backup must keep covering tasks, sessions, ideas, settings, habits, courses, ledger and notes
    text and media (notes media is a separate choice in the backup dialog).

## 5. Build and release (how the APK is made)

- Workflow: `.github/workflows/build.yml`, runs on every push to `main` and on manual dispatch.
- It installs JDK 17, Android SDK 35 + build-tools 35.0.0, and Gradle 8.10.2 (there is **no**
  `gradlew` in this repo — do not add one).
- Signing: the keystore and passwords come from GitHub Actions secrets (`KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), set up by `setup_signing.sh`. **Never ask the
  owner for the keystore, its password, or the secrets, and never commit them.**
- Output: artifact `app-release`, and the **`latest`** release:
  `github.com/Khereba1/Rakkez/releases/tag/latest` (file `Rakkez.apk`), replaced on every successful
  build.
- `bash share_zip.sh` builds a clean `<folder>-for-AI.zip` without keys, env files, build output or
  APKs, for sending the project to an AI.

## 6. What to send back (exact format)

1. A short answer in plain language: what you changed and why. The owner writes Egyptian Arabic
   mixed with English technical terms; reply the same way.
2. **One zip named `rakkez-fix1.zip`, `rakkez-fix2.zip`, …** (app name + `fix` + number, never a bare
   `fix1.zip`). It contains **only the changed and new files, complete** — never snippets, never
   diffs — with paths relative to the project root, e.g.
   `app/src/main/java/com/khereba1/app/FocusScreen.kt`.
   If you cannot produce a zip, give each file in full in its own code block with its path and say so.
3. `app/build.gradle.kts` included, with `versionCode` +1 and `versionName` raised.
4. The install command, ready to copy:
   `cd ~/rakkez && unzip -o "$(ls -t ~/storage/downloads/rakkez-fix*.zip | head -1)" -d . && git add . && git commit -m "short message" && git push`
5. One honest line that nothing was compiled or tested, and what to check first on the phone.
6. If the build fails, the owner sends the lines containing `e: ` from the Actions log. Fix only
   those lines.

## 7. How to test it (the owner has no computer)

After the push, wait for the Actions run, then install `Rakkez.apk` from the `latest` release over the
old one. Check in this order: the app opens on the tasks tab with the old data intact; add a task and
complete it; start a focus session, lock the phone for a minute and confirm the timer is still right
when you come back; let a session end and confirm the sound and notification; open notes and add one
of each type; open the ledger and add a row; run a backup and restore it. The app's own log is
`filesDir/app.log`.

## 8. Current state

- Version 3.0 is complete and stable and the owner uses it daily. Treat it as a finished app: changes
  should be small and careful, not a rewrite.
- Keep the habit of one clear change per push, a version bump, and a one-line note in your answer.
