# CartLock

**Lock the cart for 5 days. Park the temptation. Decide with a clear head.**

CartLock is a small web app that puts a rational pause between "flash sale!" and "checkout". Detective Fox guides you through a 5-day challenge: stop opening shopping apps, park tempting items instead of buying them, then decide what you truly need.

Live site (once GitHub Pages is on): https://rimatsaniyah.github.io/cartlock/

## How it works

1. **Start** the 5-day challenge.
2. **Park** every temptation with its price, shop and trigger.
3. **Check in** each day: did you avoid shopping apps, and how strong was the temptation?
4. **Review** each item after day 5. Release it (the price goes to your Saved Vault) or move it to the Planned Buy List.

## Features

- 5-day countdown with start, pause and reset
- Parking Lot with add, edit and delete; items stay locked until the timer ends
- Daily check-ins with a Detective Streak
- Money Saved calculator, saved vs. planned comparison, and a breakdown by impulse trigger
- After-decision review: lucky or regretful about items you skipped, satisfied or sad about items you bought, with a summary
- Bahasa Indonesia and English, switchable at any time
- Five Detective Fox avatars, light and dark themes, and a 4-step mini-tour
- JSON export and import for backups
- Floating speed-dial navigation on mobile, top navigation on tablet and desktop

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## Deploy to GitHub Pages

1. Make sure `index.html` is on the `main` branch.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Save. The site is live after a minute or two.

## Try the day-5 review right away

Turn on **Settings > Demo Mode**. The timer jumps to the end of day 5 and the review opens. Turning it off restores the real timer and any items you decided on during the demo.

The first visit loads sample data. Choose **Start fresh** on the dashboard to remove it.

## Behaviour worth knowing

- The timer covers the whole challenge, so an item parked on day 4 is reviewed when that challenge ends.
- Items parked after the timer ends wait for the next challenge.
- Logging a day counts toward the streak even if you opened a shopping app. Honesty is the point.

## Data and privacy

Everything is stored in your browser's `localStorage` under `cartlock:v1`, with a `schemaVersion` field. There are no accounts, analytics or servers. The only outside request is to Google Fonts, and the app falls back to system fonts offline. Clearing browser data deletes your records, so export a backup now and then.

## Tech

The whole app is one `index.html` with HTML, CSS and vanilla JavaScript. All illustrations are inline SVG.

`icons/` and `manifest.webmanifest` only supply the Detective Fox icon used when CartLock is added to a phone's home screen. The app still works without them.
