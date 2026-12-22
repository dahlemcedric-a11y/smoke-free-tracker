# Smoke-free Tracker

A single-file, no-build web app to track a smoke-free streak. Open `index.html` in any browser (works offline, mobile-first, light/dark).

## Views
The time you stopped smoking (date, time and UTC offset) is shown at the very top on every tab; tap it to change it.

Pull down at the top of the page and release to reload the app (pull to refresh).

Total and Each day show **"One cigarette would erase"** under the timer (the Now dashboard has its own version): hours smoke-free, cigarettes not smoked, money saved, cravings beaten and every health benefit unlocked so far as a badge (e.g. "Lungs start to heal", "Breathing easier"), plus the next locked ones with a countdown — loss aversion on purpose.

- **Now** (default) – dashboard: full-width day card with progress through the current 24h day; three small phase widgets (Morning 07–12, Afternoon 12–17, Evening 17–22) with the current one highlighted (100% at night); progress to the next health benefit; "One cigarette would erase" with every benefit reached and the next goals; 3-, 7-, 30- and 90-day goal cards; next achievements; daily affirmations; sticky "I beat a craving" button.
- **Total** – current day number (Day 1 = first 24h after the last cigarette, Day 2 = next 24h, …), live smoke-free timer, cigarettes not smoked, money saved, cravings beaten, and health milestones (NHS/WHO timeline) with progress to the next one.
- **Each day** – one card per 24-hour day since quitting (with its exact start → end time): progress through the day, a craving counter, and notes. A chain of squares shows every day at a glance.

## Settings (top-right button)
- Last cigarette date/time (default: 6 Nov 2026, 23:00)
- Cigarettes per day, per pack, pack price, currency (defaults: 20/day, €8.50 per 20)
- "I smoked — restart from now" resets the streak; notes are kept.

Data is stored in the browser's `localStorage` only.

## Use it on your phone
Enable GitHub Pages (Settings → Pages → Deploy from branch → `main` / root), open the URL on your phone, then "Add to Home Screen".
