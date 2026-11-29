# Gebeta Fit (ገበታ)

A free fitness app for Habesha people at home and abroad. No server, no database, no account:
everything is saved on the user's own phone.

- **Daily calorie goal** from age, height, weight, activity and goal (Mifflin–St Jeor formula). kg/cm or lb/ft.
- **Ethiopian food log**: 60 foods (injera, shiro, tibs, kitfo, buna, tella…) in English and Amharic, with real portions
  (½ injera, 1 ladle, 1 sini cup).
- **ጾም mode**: shows fasting (no animal products) foods first; optional automatic Wednesday/Friday fasting.
- **Home workouts with a timer**: First steps (10 min), Eskista cardio (15 min), Home strength (20 min), plus quick logging
  for walking, football, dancing and more.
- **Exercise guide**: 20 exercises (push-up, squat, biceps curl, chair dips, shoulder press, row, plank, lunge, glute bridge,
  superman, calf raise, Eskista shoulder shake and more). Each has a 26-second animated, step-by-step guide with a
  3D-style anatomy figure, and the muscles doing the work glow. Filter by chest, biceps, triceps, shoulders, back, abs,
  legs, glutes or calves. The same animation plays inside the workout timer.
- **Progress**: weight trend and last 7 days of calories.
- **Ethiopian calendar date** shown next to the normal date.

Calorie values are estimates per 100 g; home cooking varies (especially oil and niter kibbeh).

## Files

| File | What it is |
|---|---|
| `app.html` | The whole app (edit this one) |
| `build.sh` | Turns `app.html` into `index.html` |
| `index.html` | Built app for GitHub Pages (don't edit by hand) |
| `manifest.webmanifest`, `icon-*.png`, `sw.js` | Lets people install it on their phone and use it offline |

After editing `app.html`, run `sh fitness-app/build.sh`.

## Put it online for free

In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, and pick your branch with the **/ (root)** folder.
The app is then at `https://<your-username>.github.io/newbinyam/fitness-app/`.
On the phone, open that link and choose **Add to Home screen** to install it like an app.

## Ideas for later

- Amharic interface (not only food names)
- More foods and restaurant dishes
- Photo food scanning (needs a paid AI service and a small server, so it's left out of version 1)
- Play Store version (wrap this web app, or rebuild in Flutter)
