<p align="center">
  <img src="icons/icon-192.png" width="96" alt="CartLock icon: a detective fox holding a magnifying glass">
</p>

<h1 align="center">CartLock</h1>

<p align="center">
  <strong>Lock the cart for 5 days. Park the temptation. Decide with a clear head.</strong><br>
  <a href="https://cartlock.netlify.app"><strong>Open the app: cartlock.netlify.app</strong></a>
</p>

![CartLock dashboard with the 5-day timer, money saved and daily check-ins](docs/screenshots/dashboard.png)

Flash sales and promo notifications are built to make you buy before you think. CartLock puts a 5-day pause in between. Detective Fox helps you log tempting items instead of checking out, then walks you through each one once you've cooled off.

It is free, needs no account, and works in Bahasa Indonesia and English.

**Ringkasnya:** CartLock adalah tantangan 5 hari untuk menahan belanja impulsif. Parkir barang yang menggoda, isi check-in harian, lalu putuskan dengan kepala dingin. Bahasanya bisa diganti lewat tombol ID/EN di bagian atas.

## Contents

- [How it works](#how-it-works)
- [Features](#features)
- [On your phone](#on-your-phone)
- [Try it in two minutes](#try-it-in-two-minutes)
- [Rules worth knowing](#rules-worth-knowing)
- [Data and privacy](#data-and-privacy)
- [Run and deploy](#run-and-deploy)
- [Project structure](#project-structure)

## How it works

1. **Start** the 5-day challenge.
2. **Park** each temptation with its price, shop and trigger.
3. **Check in** once a day and be honest about how it went.
4. **Decide** after day 5: release the item and keep the money, or plan the purchase.
5. **Look back** later and record whether you feel good about the decision.

## Features

### Dashboard and 5-day timer

The ring fills one segment per day, next to a live countdown. You can start, pause or reset the challenge. Detective Fox's message changes as the days go by, and two cards show the money you've saved and the money still locked.

The dashboard is pictured at the top of this page.

### Parking Lot

Everything you're tempted by waits here behind a padlock until the timer ends. You can edit or delete items until then.

![Parking Lot with four locked items](docs/screenshots/parking-lot.png)

Add an item from any page with the yellow **+** button. Each one records the price in rupiah, the shop, and what triggered it: flash sale, boredom, promo notification, social media or a real need. A note and a link are optional.

![Form for parking a new temptation](docs/screenshots/park-form.png)

### Daily check-in

Answer one question a day, rate the temptation from 1 to 5, and leave a short note. Each completed day lights a green badge and extends your Detective Streak.

![Daily check-in with day badges and a temptation slider](docs/screenshots/check-in.png)

### Day-5 review

When the timer ends, items appear one at a time with two choices:

- **Release It** moves the price into your Saved Vault, with confetti.
- **Still Truly Needed** moves the item to your Planned Buy List.

![Reviewing one item with the two decision buttons](docs/screenshots/day-5-review.png)

### Money breakdown

Compare what you saved with what you planned or bought, and see which triggers cost you the most.

![Saved versus planned bars and a breakdown by trigger](docs/screenshots/money-breakdown.png)

### How you feel afterwards

Come back after a few days and record how each decision turned out, with an optional reason.

| Item | Good | In between | Not so good |
|---|---|---|---|
| Didn't buy | Feeling lucky | Neutral | Regretful |
| Bought | Satisfied | Neutral | Sad |

![Recording a feeling about an item](docs/screenshots/mood-review.png)

A summary card counts the results, so you can see whether waiting is paying off.

![Summary of feelings about skipped and bought items](docs/screenshots/mood-summary.png)

### Saved Vault and Planned Buy List

Both lists sit at the bottom of the Vault page. From here you can add a review, mark an item as bought, delete it, or send it back to be decided again.

![Saved Vault and Planned Buy List side by side](docs/screenshots/vault-lists.png)

### Settings and profile

Pick a detective alias and one of five fox avatars, switch language or theme, replay the tour, and manage your data.

![Settings with fox avatars, language, theme and backup options](docs/screenshots/settings.png)

### Dark mode

![Dashboard in dark mode](docs/screenshots/dark-mode.png)

## On your phone

A floating fox button in the bottom-left corner opens the menu. A 4-step tour runs on your first visit.

| Dashboard | Menu | Tour | Review |
|---|---|---|---|
| ![Mobile dashboard](docs/screenshots/mobile-dashboard.png) | ![Mobile menu](docs/screenshots/mobile-menu.png) | ![Mobile tour](docs/screenshots/mobile-tour.png) | ![Mobile review](docs/screenshots/mobile-review.png) |

To use CartLock like an app, open it in your phone's browser and choose **Add to Home Screen**.

## Try it in two minutes

1. Open [cartlock.netlify.app](https://cartlock.netlify.app). The first visit loads sample data, so nothing looks empty.
2. Go to **Settings** and turn on **Demo Mode**. The timer jumps to the end of day 5.
3. Open **Vault** and decide on the items.
4. Turn Demo Mode off. The timer and the items you decided on during the demo go back to how they were.
5. Choose **Start fresh** on the dashboard to clear the samples and begin your own challenge.

## Rules worth knowing

- There is one timer per challenge, so an item parked on day 4 is reviewed when that challenge ends.
- Items parked after the timer ends wait for the next challenge.
- A day counts toward your streak even if you opened a shopping app, as long as you log it.
- Reviewing an item in the Planned Buy List also marks it as bought.
- Choosing **Decide again** clears that item's review.

## Data and privacy

Your data stays in your browser, in `localStorage` under the key `cartlock:v1`. CartLock has no accounts, analytics or server of its own, and its code makes only one outside request, to Google Fonts. On cartlock.netlify.app, the host (Netlify) also adds a small script of its own to the page.

That also means:

- Data does not sync between devices or browsers.
- Clearing your browser data deletes it.
- Each web address has its own storage. If you used CartLock at another address, choose **Export Data** there and **Import Data** at the new one.

Backups are JSON files with a `schemaVersion`. CartLock checks a file before importing it and asks before replacing your data.

## Run and deploy

There is nothing to install or build. Download the repository and open `index.html`.

To host your own copy on Netlify:

1. Choose **Add new site**, then **Import an existing project**, and pick this repository.
2. Leave the build command empty and set the publish directory to `.`.
3. Deploy. Netlify publishes again whenever `main` changes.

Any other static host works too, including GitHub Pages.

## Project structure

```text
index.html              The whole app: HTML, CSS and vanilla JavaScript
manifest.webmanifest    Name and icons for Add to Home Screen
icons/                  Detective Fox app icons
docs/screenshots/       Images used in this README
```

All illustrations are inline SVG, drawn in code. The app has no dependencies and still runs from `index.html` alone.
