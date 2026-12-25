# Tabit - Habit Table & Streaks

An offline Android habit tracker built around a table: habits down the side, days across the top, one tap per cell. Kotlin and Jetpack Compose, and the app declares no INTERNET permission at all.

## The problem

Habit apps usually want an account and a sync service, then hide your history behind charts. Some of us want the whole month visible at once and nothing leaving the phone. Tabit is that: a grid you fill in, a score per habit, and a widget on the home screen.

## What it does

- **Table view.** Habits as rows, days as columns, tap a cell to mark it done. Positive habits ("do this") and negative habits ("do less") are both supported.
- **Scoring.** `ScoringEngine` turns the record history into a 0.0-1.0 score per habit. Positive habits score on completion rate; negative habits are inverted, so a clean day counts in your favour. Streak bonuses at 3, 7 and 30 days. Days marked "skip" are excluded rather than counted against you.
- **Streaks.** Current and best streak per habit.
- **Charts.** Per-habit progress over time.
- **Home screen widget.** A Glance widget so today's habits are one tap away.
- **Export and import.** CSV and JSON through the system file picker (FileProvider), including each habit's score.
- **Six themes**, light and dark.

## Build

Requirements: JDK 17, Android SDK 35. No signing config needed for debug builds.

```bash
./gradlew assembleDebug
```

`minSdk` is 26, `targetSdk` 35, version 1.4.0. Stack: Compose, Hilt, Room, DataStore, Glance.

## What it does not do

- No reminders or notifications yet. The manifest deliberately leaves out `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM` and `RECEIVE_BOOT_COMPLETED` until that feature exists.
- No sync, no account, no cloud backup. Data is local; `allowBackup` is on, so Android's own backup may carry it.
- No Play Store release here - this is source only.

---

Built and maintained with help from [Muse](https://muse.ai/join), my personal AI agent — try it via my invite (referral code `1RPZ2J`; redeem in Settings within 48 hours of joining and we both get 1 billion Muse tokens).
