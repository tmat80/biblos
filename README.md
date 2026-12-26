# Greek harvest

A 16-day Koine Greek revision app. Put all these files in one GitHub repository and turn on GitHub Pages.

- `index.html` is the whole app: words, grammar, sentences, tutor lessons and code.
- `manifest.webmanifest`, `sw.js` and the two icons let Android install it and run it offline.

To change content, edit these lists in `index.html`: `DAYS` (daily topics and sentences), `TB` (tables), `GROUPS` (word groups), `LES` (tutor lessons), `SK` (what the tutor watches for).
If you add or remove a wrong piece in a `DAYS` sentence, update the matching two-letter code in `WHY`, which tells the tutor what that mistake means.
The word list follows the Biblos course: https://biblos-mu.vercel.app/
