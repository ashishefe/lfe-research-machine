# The research machine

An interactive model of AI research labour, experiment compute and training compute. Change the assumptions to see the resulting pace of progress, or set a target and calculate the labour needed to reach it. The machine diagram and the equations use the same calculation engine.

The starting model comes from [Tejas Subramaniam’s post](https://x.com/TejasReal/status/2118873231872643552). The benchmark context comes from [METR’s assessment of AI’s acceleration of Anthropic’s research](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/). The page adds illustrative assumptions and extensions. Its results are conditional calculations, rather than forecasts.

Live at **https://lfe.econforeverybody.com/experiments/research-machine/**, part of the [Experiments](https://lfe.econforeverybody.com/experiments/) on Learn For Everybody.

This repository also holds three companion pages:

- **Is there an intelligence explosion?** ([live](https://lfe.econforeverybody.com/experiments/intelligence-explosion/), `site/experiments/intelligence-explosion/`): the work worth reading on that question, explained in plain words.
- **The spending puzzle** ([live](https://lfe.econforeverybody.com/experiments/spending-puzzle/), `site/experiments/spending-puzzle/`): what Anthropic's research spending can and cannot tell us about whether AI is speeding up its own research.
- **Fiddling with ASI** ([live](https://lfe.econforeverybody.com/experiments/fiddling-with-asi/), `site/experiments/fiddling-with-asi/`): the Jones / Aghion–Jones–Jones research model with an AI feedback loop, as fitted by Garicano and Imas, with dials, a map of φ and ψ, and stories to try. Its default calibration uses Garicano and Imas’s before-and-after R&D spending comparison in appendix F8, with λ = 1. The engine is a closed-form solution in `loop.js`, tested against numerical integration in `tests/fiddling.test.js`.

The menus also link to **Will AI keep speeding up, or settle down?** ([live](https://lfe.econforeverybody.com/experiments/will-ai-keep-speeding-up/)). Its code is in [its own repository](https://github.com/ashishefe/lfe-pace-of-ai-progress), so that link leads nowhere in a local copy of this one.

To run them locally, open `http://localhost:8000/experiments/intelligence-explosion/` or `.../spending-puzzle/` or `.../fiddling-with-asi/` after the command below.

## Run locally

No package installation is needed. With Python 3 installed, run:

```sh
python3 -m http.server 8000 --directory site
```

Open `http://localhost:8000/experiments/research-machine/`. The page also works directly from disk. Navigation and source links open external pages when clicked; the model needs no network connection.

## Test

With Node.js installed, run:

```sh
node --test tests/
```

The suite checks the engine, page integration, exact copy, review exports and offline build. Integration tests use a DOM stand-in; they cannot establish visual quality. Optional rendered checks in `tests/check-page.cjs` require an existing local Playwright installation and browser. Set `BROWSER_EXECUTABLE` if needed. No browser or package is downloaded by this project.

## Build a private review copy

```sh
node scripts/build-review-copy.mjs --reviewer "Name"
```

This creates `dist/research-machine-review.html`, a self-contained offline page with a dated source hash, a private-review banner and a comment tool. Omit `--reviewer` for an unnamed review copy. Open it from disk. The source page has no comment tool. Comments are stored in the browser, or held in memory when browser storage is blocked. Use “Download comments (.md)” to save them and send the file back to Ashish. Nothing is sent automatically. Storage may differ between browsers and file locations.

## Code layout

- `site/assets/`: shared theme script and house styles.
- `site/experiments/research-machine/index.html`: page text and static fallback.
- `engine.js` in that page folder: pure calculations, inverse solutions and time paths.
- `app.js`: controls, diagrams, charts and a read-only state snapshot API.
- `help.js` and `styles.css`: explanations and page styling.
- `review/`: comment tool and its styles, used only in the private build.
- `scripts/build-review-copy.mjs`: dependency-free HTML bundler.
- `tests/`: engine and integration tests, literal copy expectations and optional browser checks. `tests/refresh-fallback.cjs` regenerates static defaults after a rendering change.
- `WHAT-WE-GOT-WRONG.md`: mistakes, how we found them and what we changed.

## Do better

- AI researchers use compute themselves, which the model leaves out.
- Let compute and labour compete for one pool.
- Add endogenous feedback from capability to L, so better AI changes the supply of research labour.
- Estimate rather than assume s, a, σ and β.
- Replace the index bridge b with a measured mapping.
- The model has no calendar. Its time paths show years from a chosen starting point, without predicting dates.

## Licences

Code: [MIT](LICENSE), © 2026 Ashish Kulkarni. Words: [CC BY 4.0](LICENSE-TEXT.md). Third-party source material remains under its publishers’ terms.

The intelligence-explosion hub reads its record from `planning/hub-cards.json`, kept out of this repository so unapproved drafts never ship (when it is absent, the build uses the approved public cards in `site/experiments/intelligence-explosion/record.json`; `tests/fixtures/hub-cards.json` shows the format). After changing the data, run `python3 scripts/build-hub.py` to regenerate the page. Cards appear on the ordinary page only when `approved` is `true`; open `dist/hub-drafts-preview.html` to inspect all cards locally. The public page contains approved cards only.
