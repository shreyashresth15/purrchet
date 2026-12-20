# Purrchet 🧶🐱

A cute, free yarn calculator for crochet and knitting. Pick your craft, choose or describe a project, set your yarn and hook or needle, split the project into parts, and get metres, grams and skeins. You can save the result as a PDF.

**Website:** https://shreyashresth15.github.io/purrchet/
**Android app:** download the APK from the [Releases](../../releases) page.
**Support the project:** https://ko-fi.com/shreyashresth

## What it does

- Works for both crochet and knitting, with many stitches for each.
- Handles projects made of several parts, each with its own stitch, yarn weight, yarn type, hook or needle size and size.
- Includes templates for common projects such as scarves, beanies, cardigans, blankets, cushions and toys.
- Suggests what you could make with the yarn you already have.
- Saves your projects on your own device and makes a PDF summary on request.
- Works offline once opened. No sign-up, no ads, no tracking.

Yarn amounts are estimates, good to roughly 10 to 15 percent. Make a swatch before buying all your yarn.

## Install

**On Android (APK):**
1. Download `Purrchet-x.y.z.apk` from the [Releases](../../releases) page.
2. Open it on your phone and allow installs from that source if Android asks.
3. You may see an "unknown app" or Play Protect warning, because the app is not on the Play Store.
4. To update, you may need to uninstall the old version first, which erases saved projects. Use **Download PDF** to keep a copy of anything important.

**As a web app:** open the website in Chrome on your phone, tap the three-dot menu, then **Install app** or **Add to Home screen**.

## Privacy

Purrchet has no accounts, no analytics and no server. Your projects stay in your browser or app on your device, and the PDF is made on the device. See [privacy.html](privacy.html) and [terms.html](terms.html).

## Licence

Copyright (c) 2026 Shreyashresth. All rights reserved. You are welcome to use the app and to read the code here, but you may not copy, modify, redistribute or sell it, or present it as your own, without written permission. See [LICENSE](LICENSE).

Third-party libraries and fonts keep their own licences. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

To ask for permission to use the code, open an issue on this repository.

---

## Maintainer notes

These are for the owner of this repository.

**Hosting.** The site is plain HTML with no build step. GitHub Pages serves the `main` branch from the root folder (Settings → Pages). The repository must stay public for free Pages. Keep **Enforce HTTPS** ticked.

**Changing the app.**
- Edit `index.html` for text, colours and behaviour, then commit to `main`. The site updates in a minute or two.
- When you change any file, change `VERSION` at the top of `sw.js` (currently `purrchet-v5`) so phones pick up the update.
- The Ko-fi link is set in `index.html` at `var SUPPORT_URL='...'`.
- To rename the app, change `appName` in `capacitor.config.json` and `name` in `manifest.webmanifest`. The app id (`appId`) cannot change once the app is published on Google Play.

**Building a new APK.**
1. Go to Actions → **Build Android APK** → **Run workflow**.
2. When the run is green, download **purrchet-apk** from the bottom of the run and unzip it.
3. Rename `app-debug.apk` to `Purrchet-x.y.z.apk`.
4. Go to Releases → **Draft a new release**, create a new tag (for example `v1.0.1`), paste the release notes from the previous release, attach the APK and publish.

The APK is a debug build, and each build uses a new temporary signing key, so a new APK usually cannot install over the old one. Setting up a fixed signing key (stored in GitHub Secrets) would fix that, and is also needed before publishing on Google Play.

**Dependabot.** `.github/dependabot.yml` opens pull requests once a month for updates. Before merging one, check the title for a major version jump (for example Capacitor 6 to 7), merge it, then run **Build Android APK** and confirm it still turns green. If it fails, revert the merge.

**Keep these files together.** `vendor/LICENSE-jspdf.txt`, the `fonts/LICENSE-*.txt` files, `LICENSE` and `THIRD_PARTY_NOTICES.md` must stay in the repository, because the licences of the bundled libraries and fonts ask for that.
