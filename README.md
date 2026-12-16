# s9-qe-condensed

S9 (FMPM) exam practice in one offline page, `index.html`. Each module has two tools:

1. **📚 Condensé QE**: the past exam questions, with repeats across sessions merged into one item, most-asked first. Every item keeps its official keys, and the correction shows the high-yield fiche for the point tested.
2. **📖 High-yield**: the module's high-yield fiche, lesson by lesson, from the most to the least asked, with a search box.

Modules: Gynéco-Obstétrique, ORL-Ophtalmo-Maxillo, Santé mentale, Urgences-Réa-Soins palliatifs-Plastique.
Each fiche lesson links to its course files on Google Drive (📄 Cours), and the menu links the module Drive folders, the [Drives FMPM promo 22-23](https://linktr.ee/fmpmpromo22.23) and the [Recensement S9](https://round-coast-348.notion.site/recensesement-s9-3d128133010d802783b6da14847f4ccb?source=copy_link).

Your progress is saved in your browser only.

## Rebuild

The page is generated from the main question bank, [achma-learning/qe](https://github.com/achma-learning/qe), by its `tools/build-standalone.js`. Don't edit `index.html` by hand: fix the bank, then rebuild.

- **Automatic:** the "Rebuild page" workflow runs every day (or from Actions → Rebuild page → Run workflow) and commits `index.html` when the bank's S9 data changed.
- **By hand**, with both repositories side by side:

  ```sh
  node qe/tools/build-standalone.js s9 s9-qe-condensed/index.html
  ```
