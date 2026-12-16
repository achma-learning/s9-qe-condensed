# s9-qe-condensed

S9 (FMPM) exam practice in one offline page, `index.html`. Each module has four tools:

1. **📚 Condensé QE**: the past exam questions, with repeats across sessions merged into one item. The most-asked come first, and every item keeps its official keys.
2. **✅ Condensé HY + correction**: the same questions, ordered by high-yield lesson rank. The correction shows the high-yield fiche for the point tested.
3. **📖 High-yield**: the module's high-yield fiche (PDF data), lesson by lesson.
4. **🧠 Quiz + correction**: true/false cards built from the fiches, then the full answer key. These are not official statements.

Modules: Gynéco-Obstétrique, ORL-Ophtalmo-Maxillo, Santé mentale, Urgences-Réa-Soins palliatifs-Plastique.
Your progress is saved in your browser only.

## Rebuild

The page is generated from the main question bank, [achma-learning/qe](https://github.com/achma-learning/qe), by its `tools/build-standalone.js`. Don't edit `index.html` by hand: fix the bank, then rebuild.

- **Automatic:** the "Rebuild page" workflow runs every day (or from Actions → Rebuild page → Run workflow) and commits `index.html` when the bank's S9 data changed.
- **By hand**, with both repositories side by side:

  ```sh
  node qe/tools/build-standalone.js s9 s9-qe-condensed/index.html
  ```
