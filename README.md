# s9-qe-condensed

S9 (FMPM) exam practice in one offline page, `index.html`:

- **📚 Condensé**: the past exam questions, with questions repeated across sessions merged into one item. The most-asked come first, and every item keeps its official keys.
- **▶ HY · questions officielles**: the same real questions, ordered by high-yield lesson rank. The correction shows the high-yield fiche for the point tested.
- **🧠 Quiz fiche**: true/false cards built from the high-yield fiches. These are not official statements.
- **📖 Fiche HY**: each module's high-yield fiche as a readable page.
- **📄 Quiz + corrigé**: the whole quiz with its answer key.

Modules: Gynéco-Obstétrique, ORL-Ophtalmo-Maxillo, Santé mentale, Urgences-Réa-Soins palliatifs-Plastique.
Your progress is saved in your browser only.

## Rebuild

The page is generated from the main question bank, [achma-learning/qe](https://github.com/achma-learning/qe), by its `tools/build-standalone.js`. Don't edit `index.html` by hand: fix the bank, then rebuild.

- **Automatic:** the "Rebuild page" workflow runs every day (or from Actions → Rebuild page → Run workflow) and commits `index.html` when the bank's S9 data changed.
- **By hand**, with both repositories side by side:

  ```sh
  node qe/tools/build-standalone.js s9 s9-qe-condensed/index.html
  ```
