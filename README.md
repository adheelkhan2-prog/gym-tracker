# Gym Tracker

An offline Android gym log built with Expo / React Native: plan your training week, log every set in a
tap or two, and watch your lifts go up.

**▶ [Try the live demo in your browser](https://adheelkhan2-prog.github.io/gym-tracker/)** (example data, no install)
· **[Download the Android APK](https://github.com/adheelkhan2-prog/gym-tracker/releases/latest)**

## What it does

- **Today**: today's workout from your program, a 5-minute warm-up, your supplements and your week at a glance.
- **Workout**: one exercise per page with sets pre-filled from last time, or a step up when you've earned it
  (progressive overload), − / + steppers for weight or machine pin and reps, a rest timer, and swaps to
  exercises that train the same muscles.
- **Programs**: seven built-in splits (Upper Body 5-Day, Push / Pull / Legs, Upper / Lower, Full Body, Bro
  Split, Arnold Split and more) plus a builder for your own.
- **How to**: 3D clay renders for 120+ exercises with the worked muscles highlighted, demo videos, tips and
  an interactive 3D muscle model.
- **Progress**: a workout calendar, charts per exercise, personal records, weekly volume and a muscle heat map.
- **Supplements**: per-supplement reminders with Taken / Not yet actions and streaks.
- **Settings**: light and dark themes, kg or lb, rest-timer sound.

Fully offline: all data stays on the phone. No accounts, no analytics.

## Develop

```bash
npm install
npx expo start          # dev server
npx tsc --noEmit        # typecheck
npx expo lint           # lint
npx jest                # unit tests
```

The browser demo (`demo/`) renders the real screens with example data. The **Deploy web demo** workflow
builds it and publishes it to GitHub Pages on every push to `main`.

Build an APK locally (needs the Android SDK and Java 21):

```bash
npx expo prebuild --platform android
cd android && ./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a
```

The APK lands in `android/app/build/outputs/apk/release/`. On GitHub, the
**Build Android APK** workflow does this on every push to `main` and attaches
the APK to the run.

## Credits and licences

Code: MIT (see `LICENSE`). Assets keep their own licences, listed in full in
[`src/data/asset-licences.md`](src/data/asset-licences.md) and in the app under Settings → Credits:

- 3D muscle model: [Z-Anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy), based on
  [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/), via the
  [Gymmetry muscle map](https://github.com/kalibismail/gymmetry-muscle-model): CC BY-SA 4.0.
- Clay exercise images: rendered for this app from the muscle model above and the
  [MakeHuman / MPFB2](https://github.com/makehumancommunity/mpfb2) body (CC0): CC BY-SA 4.0.
- Exercise photos: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (Unlicense, public domain).
- Fonts: Bricolage Grotesque and Figtree (SIL Open Font License).
