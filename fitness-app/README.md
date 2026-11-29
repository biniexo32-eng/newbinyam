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
- **6-week training plan**: 3 workouts a week, Easy (weeks 1–2) → Medium (3–4) → Hard (5–6), with more sets and
  shorter rests each week. Days: chest/shoulders/triceps, legs/glutes, back/biceps/core. Progress is saved.
- **Exercises by muscle**: 56 exercises for chest, shoulders, biceps, triceps, back, abs, quads, hamstrings, glutes
  and calves, each sorted Easy → Medium → Hard, with real photos, main/secondary muscles, equipment and steps.
- **Meal photo scan**: take a photo of your plate and Claude estimates each food, the grams and the calories; you can
  adjust the grams before adding it. Works when the app is opened inside the Claude app (it uses the viewer's own Claude).
- **Coach tips**: personal tips from your food, protein, fat, water, sleep, steps, workouts and fasting days.
  Inside Claude there is also an "Ask AI coach" button for a short personal plan.
- **Move tracker** (phone motion sensors, three modes):
  - *Walk & run*: counts steps and detects still / walking / brisk walking / running, with distance and calories.
  - *Count reps*: squats, lunges, high knees, sit-ups, biceps curls (phone tilt), jumping jacks, jump rope, burpees,
    squat jumps, shoulder press, Eskista shakes (motion bounces) and push-ups (touch the screen with your chest).
    Each exercise says where to hold the phone; ±1 buttons fix any miscount.
  - *Any sport*: dancing, football, cycling, housework and more, measured as light / moderate / vigorous effort.
  Results are saved as workouts with calories. Sensors work in the installed web app (GitHub Pages → Add to Home
  screen); the Claude app blocks them, but push-ups by touch work everywhere. All-day background counting would need
  a native app.
- **Daily check-in**: water glasses (target from your weight and workouts), sleep and steps.
- **Health numbers**: BMI calculator with gauge and healthy weight range, body fat % (US Navy tape method),
  waist-to-height ratio, daily water, protein need, heart-rate zones, BMR and daily energy.
- **Progress**: weight trend and last 7 days of calories.
- **Ethiopian calendar date** shown next to the normal date.

Calorie values are estimates per 100 g; home cooking varies (especially oil and niter kibbeh).

## Exercise photos and data

From [free-exercise-db](https://github.com/yuhonas/free-exercise-db), released into the **public domain** (Unlicense,
see `ex-img/LICENSE-free-exercise-db.md`). Free for any use, including commercial. Photos are kept at full size (850 px) as sharpened WebP.

## Files

| File | What it is |
|---|---|
| `app.html` | The whole app (edit this one) |
| `build.sh` | Turns `app.html` into `index.html` |
| `index.html` | Built app for GitHub Pages (don't edit by hand) |
| `exercises.json`, `ex-img/` | Exercise data and photos |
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
