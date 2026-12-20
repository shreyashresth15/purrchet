# Third-party notices

Purrchet's own code, text, icons and drawings are copyright (c) 2026 Shreyashresth, all rights reserved (see `LICENSE`).

The parts below are made by other people and keep their own licences. The restrictions in `LICENSE` do not apply to them.

## In the website and the Android app

| Component | Used for | Licence | Where the licence text is |
|---|---|---|---|
| jsPDF 4.2.1 (James Hall, yWorks GmbH and contributors) | Saving the PDF summary | MIT | `vendor/LICENSE-jspdf.txt`, and the notices inside `vendor/jspdf.umd.min.js` |
| pako 2.1.0 (bundled inside jsPDF) | Compression inside the PDF | MIT AND Zlib | Notice inside `vendor/jspdf.umd.min.js` |
| Fredoka | Headings | SIL Open Font License 1.1 | `fonts/LICENSE-Fredoka.txt` |
| Nunito | Body text | SIL Open Font License 1.1 | `fonts/LICENSE-Nunito.txt` |
| Patrick Hand | Handwritten text | SIL Open Font License 1.1 | `fonts/LICENSE-PatrickHand.txt` |

The font files come from the Fontsource packages, which repackage the original fonts as web fonts.

## Only in the Android app (added when the app is built)

| Component | Licence |
|---|---|
| Capacitor (`@capacitor/core`, `@capacitor/android`, `@capacitor/filesystem`, `@capacitor/share`) | MIT |
| Android libraries pulled in by Capacitor, such as AndroidX | Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0) |

## Build tools (not shipped to users)

`@capacitor/cli` and `@capacitor/assets` (MIT) are used only to build the app.

If you believe a component is missing or credited wrongly, please open an issue on this repository.
