# JEE Formula Sheet

A single-page, searchable formula sheet for **JEE Mains** revision. It covers Physics, Chemistry and Mathematics, grouped by chapter, with a recall mode for self-testing.

**Live site:** `https://<your-username>.github.io/<repo-name>/`

## Features

- **479 formulas** across **51 chapters**: 17 Physics, 13 Chemistry, 21 Maths.
- **Search across all subjects.** Type a word such as `Bernoulli`, `Nernst` or `tangent` and matching formulas appear instantly.
- **Recall mode.** Every formula is blurred. Tap a card to reveal it, then tick it once you can write it from memory.
- **Progress tracking.** Tick formulas you know. Counts and progress bars update per subject. Ticks are saved in your browser (`localStorage`).
- **Hide known.** Remove ticked cards so only your weak formulas remain.
- **Chapter chips.** Jump straight to any chapter in the current subject.
- **Light and dark themes.** Follows your system setting.
- **Mobile friendly.** Works at phone width with no horizontal page scroll.
- **No build step, no dependencies.** One `index.html` file. The only external request is Google Fonts, and the page still works without it.

## How to use it for revision

1. Pick a subject tab and open a chapter.
2. Turn on **Recall mode**.
3. For each card, try to write the formula on paper first, then tap to check.
4. Tick the ones you got right. Leave the others unticked.
5. Turn on **Hide known** and repeat on what is left.
6. Reset ticks with **Reset ticks** (tap twice to confirm) when you start a new revision cycle.

## Run locally

Open `index.html` in any browser. No server is needed.

To serve it locally instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a new repository on GitHub.
2. Add `index.html` and `README.md` to the repository root and push:

   ```bash
   git init
   git add index.html README.md
   git commit -m "Add JEE formula sheet"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```

3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then click **Save**.
6. After a minute, the site is live at `https://<your-username>.github.io/<repo-name>/`.
7. Replace the placeholder link at the top of this README with your real URL.

## Add or edit formulas

All content lives in the `<script>` block of `index.html`, in three arrays: `PHY`, `CHE` and `MAT`. Each chapter looks like this:

```js
{n: 'Chapter name', f: [
  ['Formula name', `v = u + at`],
  ['Another formula', `s = ut + ½at<sup>2</sup>`]
]}
```

Formulas are written as small pieces of HTML. Two helpers make them easier to write:

| Helper | Output | Example |
| --- | --- | --- |
| `fr(a, b)` | Stacked fraction | `` `${fr('v − u','t')}` `` |
| `sq(x)` | Square root with overline | `` `${sq('b<sup>2</sup> − 4ac')}` `` |

Use `<sub>` and `<sup>` for subscripts and superscripts. Write `&lt;` and `&gt;` for the symbols `<` and `>` inside formulas. Search and progress counts update automatically when you add entries.

To change colours or fonts, edit the CSS variables at the top of the `<style>` block (`--acc-p`, `--acc-c`, `--acc-m` set the accent colour for each subject).

## Project structure

```
.
├── index.html   # the whole site: markup, styles, data and script
└── README.md
```

## Accuracy

The formulas were written from memory and have not been verified against a textbook or coaching module. Check anything you are unsure about against your own study material before relying on it in a test. If you find a mistake, please open an issue or a pull request.

The sheet targets JEE Mains. It leaves out JEE Advanced-only topics and organic named reactions.

## Contributing

Corrections and additions are welcome.

1. Fork the repository.
2. Edit the relevant array in `index.html`.
3. Open the file in a browser and check that your formula renders and the search finds it.
4. Open a pull request with a short description of the change.

## License

Released under the [MIT License](https://opensource.org/licenses/MIT). Add a `LICENSE` file to the repository if you want the license to be explicit.
