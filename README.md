# Ice Tray: public pages

The public website for **Ice Tray**, an iPhone app by AppHazard Studios: freeze the apps you doomscroll. To open
one, first melt it with 2 slow breaths, then decide if you really want to use it. No account, no tracking, no data
collected. Free for 1 app; with Ice Tray Pro, freeze unlimited apps. The App Store listing is "Ice Tray: Stop
Doomscrolling". The app was called Thaw until 12
November 2026.

This repository holds only the pages the App Store and the app link to. The app's code lives elsewhere.

| Page | Source | Published at |
|---|---|---|
| Home | [`index.md`](index.md) | https://apphazard-studios.github.io/ice-tray-site/ |
| Privacy policy | [`privacy.md`](privacy.md) | https://apphazard-studios.github.io/ice-tray-site/privacy/ |
| Terms of use | [`terms.md`](terms.md) | https://apphazard-studios.github.io/ice-tray-site/terms/ |
| Support | [`support.html`](support.html) | https://apphazard-studios.github.io/ice-tray-site/support/ |

Built by GitHub Pages with Jekyll: `_config.yml`, one layout in `_layouts/default.html` (system fonts, light and
dark, no scripts, no cookies, no analytics) and the icons in `assets/`. `icon.png` is the app's own icon (`App/Assets.xcassets/ThawIcon.imageset/ThawIcon-Default.png`
in the app repo, v9 since 1 Dec 2026); `favicon.png` (64 px) and `apple-touch-icon.png` (180 px) are scaled from it. If
the app icon changes, copy it again. `shots/` holds the six App Store frames (the app repo's
`docs/appstore/final-v3/iphone-6.9`, scaled to 552 px wide); if the App Store set changes, copy them again. The front page's App Store button reads `app_store_url` in `_config.yml`: empty
shows "Coming soon to the App Store"; the GitHub Action `.github/workflows/app-store-link.yml` does that by itself: every hour it asks Apple's public lookup whether app 6838632752 is live, and once it is, it sets the link, commits and rebuilds the site. Until then it makes an empty commit every 45 quiet days, because GitHub stops hourly checks after 60 days without commits.

Voice: the front page follows the App Store page (name, subtitle, the six frames, then three reasons and Mike's
note). Support is short answers in drop-down lists, so people open only the one they need; it's plain HTML, so
each question is a `<details>`. The privacy policy and terms use
the standard structure and register of a real policy, and must match the App Store privacy label (Data Not Collected). How to publish it: [`PUBLISH.md`](PUBLISH.md).

Keep `privacy.md` and `support.md` true to the app: when the app's `docs/privacy.md`, `docs/support.md` or its
in-app privacy screen (`App/PrivacyView.swift`) change, change these too, and the other way round.

Contact: [apphazardstudios@gmail.com](mailto:apphazardstudios@gmail.com).

© AppHazard Studios. All rights reserved.
