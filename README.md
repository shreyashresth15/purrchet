# Purrchet

A cute yarn calculator for crochet and knitting. Pick your craft, describe or choose a project, choose yarn and hook, split the project into parts, and get metres, grams and skeins.

It is a plain website (no build step), so it can be hosted free on GitHub Pages. It also installs on Android as an app, and this repo can build a real APK for free on GitHub.

## 1. Put the website online (GitHub Pages)

1. Create a new repository on GitHub, for example `purrchet`. Public is required for free Pages on a free account.
2. Upload everything in this folder to the repository (on the repo page choose **Add file → Upload files**, drag the files and folders in, and commit). Make sure `index.html` is at the top level, not inside another folder. Hidden files such as `.nojekyll` and `.github` must be included, so drag the whole contents rather than selecting files by hand.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. After a minute, your site is at `https://YOUR-USERNAME.github.io/purrchet/`.
5. Back on the same Pages screen, tick **Enforce HTTPS** so the site only opens over a secure connection.

## 2. Use it as an Android app right away (no APK needed)

1. Open your site address in Chrome on the phone.
2. Tap the three-dot menu, then **Install app** (or **Add to Home screen**).
3. Purrchet appears on the home screen with its own icon, opens full screen and works offline.

## 3. Build a real APK file (free, on GitHub)

1. In your repository open the **Actions** tab. If asked, click to enable workflows.
2. Choose **Build Android APK** on the left, then **Run workflow**.
3. Wait about 5 to 10 minutes. Open the finished run and download **purrchet-apk** at the bottom. Unzip it to get `app-debug.apk`.
4. Send the APK to your phone and open it. Android will ask you to allow installs from that source.

This APK is a debug build, which is fine for using it yourself and sharing with friends. Publishing on Google Play needs a signed release build and a Google Play developer account, which is a separate step.

## PDF summary

The results page has a **Download PDF** button. The PDF (totals, parts table and drawings) is made on the device and never uploaded. In a browser it downloads like any file. In the Android app it opens the phone's share sheet so you can save it to Files, Drive or send it on. The PDF tool is bundled in `vendor/`, so it also works offline.

## 4. Privacy policy, terms and Buy Me a Coffee

- `privacy.html` and `terms.html` are included and linked from the footer of the app. After you put the site online they live at `https://YOUR-USERNAME.github.io/REPO/privacy.html` and `.../terms.html`. If you ever publish on Google Play, use the privacy address in the store listing. These pages are plain-language templates, not legal advice, so read them and change anything that is not true for you.
- The "Contact" line in both pages becomes a link to your repository's Issues page automatically when the site is on GitHub Pages.
- **Buy Me a Coffee:** create a free page at buymeacoffee.com and check the payout options offered for your country while you set it up. Then open `index.html`, find `var SUPPORT_URL='';` and paste your page link between the quotes, for example `var SUPPORT_URL='https://www.buymeacoffee.com/yourname';`. The "Buy me a coffee" buttons stay hidden until you do. The same works for a Ko-fi or other tip-page link. If you later publish on Google Play, read Google's current rules on donation links inside apps first.

## Changing things later

- Edit `index.html` for text, colours and behaviour.
- When you change any file, change `VERSION` at the top of `sw.js` (for example `purrchet-v3`) so phones pick up the update.
- To rename the app, change `appName` in `capacitor.config.json` and `name` in `manifest.webmanifest`. To change the app id, edit `appId` in `capacitor.config.json`.
- The app icon source is `icons/icon.svg`.

## Notes

- Saved projects are stored in the browser or app on that device only.
- The "describe it" box matches common project words to templates. (Inside Claude, the same box can ask Claude to split a custom idea into shapes.)
- Yarn amounts are estimates, good to roughly 10 to 15 percent. Make a swatch before buying all your yarn.
- Fonts are bundled in `fonts/` (Fredoka, Nunito and Patrick Hand, all under the SIL Open Font License), so the app does not need the internet. Keep the `LICENSE-*.txt` files next to them, because that licence asks for it.
- `.github/dependabot.yml` makes GitHub check once a month for updates to the Android build tools and open a pull request when there is one. Read and merge those to keep the app patched.
- There is no `LICENSE` file for your own code yet. If the repository is public and you want others to be allowed to reuse it, add one (the MIT licence is a common friendly choice). Without one, the default is that nobody else may reuse it.
