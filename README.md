# 232 → 199 — install on your iPhone

A self-contained tracker for the 28-week regimen. No account, no server, no
tracking. Everything you log stays on your phone.

---

## Put it online (once, ~5 minutes)

You need a free GitHub account. This gives the app a real web address, which is
what lets iOS treat it as an installed app and keep your data safe for the full
six months.

1. Go to **github.com** and sign in (or create a free account).
2. Click **+** in the top right → **New repository**.
3. Name it `regimen` · set it to **Public** · click **Create repository**.
4. On the next screen click **uploading an existing file**.
5. Drag in **all 8 files** from this folder:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-32.png`,
   `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
   (Don't upload this README — it doesn't matter either way.)
6. Click **Commit changes**.
7. Go to the repo's **Settings** tab → **Pages** in the left sidebar.
8. Under *Branch*, pick **main** and **/ (root)** → **Save**.
9. Wait about a minute, then reload that page. It will show your address:
   `https://YOUR-USERNAME.github.io/regimen/`

---

## Add it to your home screen

1. Open that address in **Safari** on your iPhone. It must be Safari — Chrome
   on iOS can't install web apps.
2. Tap the **Share** button (square with an arrow, at the bottom).
3. Scroll down and tap **Add to Home Screen**.
4. Tap **Add**.

You now have an app icon. Opening it launches full screen with no browser bars,
and it works with no signal — useful at 5:45 AM and in gym basements.

---

## Using it

**Progress** — your 7-day average, how far you are along the 232 → 199 rail,
and whether you're ahead of or behind the plan line. Log your weight here every
morning: same time, after the bathroom, before you drink anything.

**Today** — exactly what you're doing today. On lift days each exercise expands
to three set rows, and last session's numbers appear both as a reminder line and
as ghost text in the fields, so you always know what you're trying to beat.
"Copy last session" fills them in if you're just repeating.

**Log** — weekly averages (the number that actually matters), every weigh-in,
waist and resting heart rate, and your most recent lift for each exercise.

**Plan** — all 28 weeks. Tap a week to expand it. Tap any session to open it,
including past ones — that's how you log a workout you forgot to record.

The weigh-in sheet has ‹ › arrows if you need to enter a weight for a past day.

---

## Back up your data — this part matters

Your data lives in Safari's storage for this one website. Three things wipe it:
clearing Safari website data, deleting the home-screen app, or iOS reclaiming
storage from a site you haven't opened in a long time.

So: once a month, open **⚙ → Download backup**. It saves a small `.json` file to
your Files app. If anything is ever lost, **⚙ → Restore from backup** puts it all
back. The settings screen shows how long it's been since your last backup and
turns that date red after two weeks.

Opening the app regularly is itself protection — iOS only reclaims storage from
sites you've stopped visiting.

---

## Changing the plan

Everything is in `index.html`. Near the top of the `<script>` block:

- `START` — the Monday week 1 begins
- `START_W`, `GOAL_W`, `P1_END_W` — 232, 199, and the Nov 15 target
- `P1_RATE`, `P2_RATE` — assumed pounds per week, which draw the plan line
- `RACE_DATE` — the 5K
- `EXA` / `EXB` — the two lifting days
- `W1` — the 13-week run progression
- `P2` — the repeating 4-week cycle for weeks 14–28

Edit, re-upload the file to GitHub, then force-close and reopen the app twice
(the service worker serves the old copy once before it updates).
