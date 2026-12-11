# Denis Andrikov — research, code and interactive learning

A static portfolio for biomedical AI, control systems and open education. The site uses HTML, CSS and JavaScript, with local fonts and illustrations. It has no runtime package dependencies or build step. All expertise panels and projects remain readable without JavaScript; JavaScript adds theme selection, an English/Russian checkbox with a saved preference, accessible tabs and project filters.

## Local development

From this repository:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open the server in your local browser. Edit `index.html`, `styles.css`, `theme.js` or `script.js` and reload. Cloud tasks should use the existing isolated checkout; do not create a worktree unless explicitly requested. Restart the server in each new task.

## Checks

Python 3.12 and Node.js 22 or newer are recommended. Node dependencies are development tools only:

```sh
npm ci
npm run check
npx playwright install --with-deps chromium
npm test
```

If Chromium is already installed, use it without downloading another browser:

```sh
PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH=/usr/bin/chromium npm test
```

Playwright starts its own server on port 8765. The tests cover themes, Russian translation and persistence, blocked storage, keyboard tabs, filters, no-JavaScript content, reduced motion, mobile overflow and automated WCAG checks in both themes and in Russian. External requests are blocked during tests, so the portfolio must work entirely from its own assets. The tests do not validate the external educational applications or establish full accessibility conformance.

`npm run check` also validates local assets, fragment and ARIA references, SVG syntax, JavaScript syntax, and citation-selection failure cases. The `Site checks` GitHub Actions workflow runs these checks and browser tests on pushes and pull requests. Failure artifacts are retained for seven days.

GitHub Pages can continue serving the repository root from the configured publishing branch. No generated build directory is required. The check workflow does not publish changes.

## Update content

Project copy and links live in `index.html`; the full content is available to search engines without executing JavaScript. Each card describes the task, methods and something a visitor can explore. The control course, Stepik course and Bauman AI video library remain in the teaching-resources section. The contact section has no new contact actions or CV download.

The profile highlights describe the fourteen linked interactive labs (Graph-EVT guide, when-and-where research labs, EVT propagation, sEEG + MRI, survival explorer, wavelets, reservoirs, Neural ODE, GPT-2, autoencoders, fuzzy networks, overlay clustering, graph neural networks and LLM agents; the LLM course page is not counted), three expertise areas, and English/Russian learning resources. These replace unverified, changing publication/repository/playlist totals. Recount the linked labs if the selection changes.

Publication titles and years are inherited from the previous site and still need confirmation against the public ORCID record. Refresh the selected entries with:

```sh
python3 tools/refresh_publications.py
```

The command retrieves public ORCID metadata over verified HTTPS, requires one unique self-referential DOI for each selected topic, and then replaces the marked publication block with exact titles, years, journals and direct DOI links. It fails before changing the page if metadata is missing or ambiguous; review `SELECTION` when intentionally choosing different papers. An already downloaded official ORCID works JSON can also be supplied with `--input path/to/works.json`. Review the resulting diff and run the checks before publishing. Focus summaries describe research topics, not individual authorship contributions or unverified performance claims.

The publication entries still link to the ORCID record; the metadata refresh was blocked during initial setup and has not yet been rerun. Verify the selected works before replacing those links with individual DOIs.

The 2026 cardiac surgery paper (*Medical Doctor and Information Technologies*, no. 3, pp. 164–180) was added on 2026-12-12. Its English and Russian titles and DOI come from the [journal page](https://www.vit-j.ru/jour/article/view/415). It is listed in `PINNED` in the refresh script, so a refresh keeps it whether or not ORCID includes it.

The profile photograph is the previous Kaggle portrait, restored with the owner's confirmation and stored locally at `assets/portrait.png`. It does not require an external request when the page loads. Original source: `https://storage.googleapis.com/kaggle-avatars/images/6828784-kg.png?t=2024-10-09-17-14-20`.

## Interactive library

The `#library` section (04 / Interactive library) is an educational catalog of the browser labs from the `D2718281828nis` repositories, plus the survival explorer published under `AI-is-out-there`. Each entry has a topic, a one-line description taken from the lab's own page or README, the live lab link (with the Russian version where one exists) and its source repository. The labs are hosted by their source repositories; this site only links to them.

| Lab | Topic | Live (EN) | Live (RU) | Source |
| --- | --- | --- | --- | --- |
| Graph-EVT: From Extreme to Source | Extreme events guide | [open](https://d2718281828nis.github.io/EVT-educational-demo/index) | [открыть](https://d2718281828nis.github.io/EVT-educational-demo/index?lang=ru) | [EVT-educational-demo](https://github.com/D2718281828nis/EVT-educational-demo) |
| When and Where: Research Labs | Extreme events, research | [open](https://d2718281828nis.github.io/Educational-Live-Demo/) | [открыть](https://d2718281828nis.github.io/Educational-Live-Demo/ru/) | [Educational-Live-Demo](https://github.com/D2718281828nis/Educational-Live-Demo) |
| Kuramoto Propagation Explorer | Extreme events, graphs | [open](https://d2718281828nis.github.io/EVT-educational-demo/kuramoto/) | — | [EVT-educational-demo](https://github.com/D2718281828nis/EVT-educational-demo) |
| sEEG + MRI Multimodal Lab | Biomedical AI | [open](https://d2718281828nis.github.io/BioMedAI-sEEG-core-of-epilepsy/?lang=en) | [открыть](https://d2718281828nis.github.io/BioMedAI-sEEG-core-of-epilepsy/?lang=ru) | [BioMedAI-sEEG-core-of-epilepsy](https://github.com/D2718281828nis/BioMedAI-sEEG-core-of-epilepsy) |
| Survival Time Explorer | Biomedical AI, survival | [open](https://ai-is-out-there.github.io/heart-forecast-site/?lang=en) | [открыть](https://ai-is-out-there.github.io/heart-forecast-site/?lang=ru) | [heart-forecast-site](https://github.com/AI-is-out-there/heart-forecast-site) |
| Wavelet Lab | Signal processing | [open](https://d2718281828nis.github.io/Math-Wavelets_fundamentals/?lang=en) | [открыть](https://d2718281828nis.github.io/Math-Wavelets_fundamentals/?lang=ru) | [Math-Wavelets_fundamentals](https://github.com/D2718281828nis/Math-Wavelets_fundamentals) |
| Reservoir Computing Explainer | Time series, dynamics | [open](https://d2718281828nis.github.io/ML-Reservoir_Computing/) | [открыть](https://d2718281828nis.github.io/ML-Reservoir_Computing/ru/) | [ML-Reservoir_Computing](https://github.com/D2718281828nis/ML-Reservoir_Computing) |
| Neural ODE, Step by Step | Dynamics, Neural ODE | [open](https://d2718281828nis.github.io/neuro-GAT-Kuramoto-NeuroODE/) | [открыть](https://d2718281828nis.github.io/neuro-GAT-Kuramoto-NeuroODE/) | [neuro-GAT-Kuramoto-NeuroODE](https://github.com/D2718281828nis/neuro-GAT-Kuramoto-NeuroODE) |
| From Text to the Next Token (GPT-2) | Language models | [open](https://d2718281828nis.github.io/ML-Transformers/) | [открыть](https://d2718281828nis.github.io/ML-Transformers/ru/) | [ML-Transformers](https://github.com/D2718281828nis/ML-Transformers/tree/main/explainer) |
| Autoencoder Explainer | Representation learning | [open](https://d2718281828nis.github.io/ML-Transformers/autoencoders/) | [открыть](https://d2718281828nis.github.io/ML-Transformers/autoencoders/ru/) | [ML-Transformers](https://github.com/D2718281828nis/ML-Transformers/tree/main/explainer/autoencoders) |
| How Fuzzy Neural Networks Work | Fuzzy logic, neural networks | [open](https://d2718281828nis.github.io/Fuzzy-fundamentals/?lang=en) | [открыть](https://d2718281828nis.github.io/Fuzzy-fundamentals/?lang=ru) | [Fuzzy-fundamentals](https://github.com/D2718281828nis/Fuzzy-fundamentals) |
| Overlay Clustering Lab | Machine learning, graphs | [open](https://d2718281828nis.github.io/ML-overlay-problem/?lang=en) | [открыть](https://d2718281828nis.github.io/ML-overlay-problem/?lang=ru) | [ML-overlay-problem](https://github.com/D2718281828nis/ML-overlay-problem) |
| How Graph Neural Networks Work | Graph neural networks, validation | [open](https://d2718281828nis.github.io/ML-MachineLearning-Graphs/) | [открыть](https://d2718281828nis.github.io/ML-MachineLearning-Graphs/) | [ML-MachineLearning-Graphs](https://github.com/D2718281828nis/ML-MachineLearning-Graphs) |
| From One Token to a Team of Agents | LLM agents | [open](https://d2718281828nis.github.io/LLM_AI_agents/explainer/) | [открыть](https://d2718281828nis.github.io/LLM_AI_agents/explainer/ru/) | [LLM_AI_agents](https://github.com/D2718281828nis/LLM_AI_agents) |
| LLM AI Agents: 13 Lessons | LLM agents course | [open](https://d2718281828nis.github.io/LLM_AI_agents/) | [открыть](https://d2718281828nis.github.io/LLM_AI_agents/ru/) | [LLM_AI_agents](https://github.com/D2718281828nis/LLM_AI_agents) |

The list was compiled on 2026-10-30 from the repositories that have GitHub Pages enabled; every link returned HTTP 200 on that date. The Graph-EVT guide was added the same day; the EVT repository root now serves the guide and the Kuramoto explorer moved to `kuramoto/`. The guide selects Russian with `?lang=ru`. The Overlay Clustering Lab was added on 2026-11-08 (both language links returned HTTP 200); it selects the language with `?lang=en|ru`. The Graph Neural Networks lab was added on 2026-11-22; its single page contains both English and Russian.

On 2026-12-11 six labs were added (When and Where, sEEG + MRI, Survival Time Explorer, Wavelet Lab, Neural ODE and fuzzy neural networks), the Russian course page was linked, and the Graph-EVT, GPT-2, overlay and course descriptions were updated to match new sections. The six new labs, the English Graph-EVT and GPT-2 pages and the Russian course page opened in headless Chromium without script errors; the other links were checked for HTTP 200 only. The Neural ODE page has an on-page language switch and no language parameter. The Survival Time Explorer is served from `AI-is-out-there/heart-forecast-site`, which holds only the page; its source link points there. The two biomedical labs show patient-derived research data; keep the "research demo" wording in their descriptions.

Two other published pages are not listed: `AI-is-out-there/River-Biomed` is a project and investor site, and `AI-is-out-there/project-neuro-history` is a timeline rather than a lab. `TAUforPython.github.io` is excluded because it only serves an unmodified blog template. To add a lab, append a `library-item` to the list in `index.html`, add a row here and update the expected count in `tests/portfolio.spec.js`.

## Habr writing

The Articles navigation link leads to the Habr archive entry in the Research section. It points to the owner-supplied profile at [DenisDenisMIS on Habr](https://habr.com/ru/users/DenisDenisMIS/articles/). The archive link works without JavaScript and does not fetch external content while the portfolio loads.

This section links directly to the author's full archive. It does not scrape Habr, load external article content, or require Habr network access for local development.

## Content sources

Project and lab descriptions were reviewed against these public repository snapshots. Rows reviewed on 2026-12-11 cover the README and page text, not a rerun of the experiments:

| Source | Reviewed commit | Date | Used for |
| --- | --- | --- | --- |
| [Graph-EVT-agent](https://github.com/D2718281828nis/Graph-EVT-agent) | `af24d156a328c050acf8697126042be47d238eec` | 2026-12-11 | Deterministic detection, dependence graphs, ranking and optional learned models |
| [EVT educational demo](https://github.com/D2718281828nis/EVT-educational-demo) | `b5210df83de444f08c09e2c91e223d38102b1cfb` | 2026-12-11 | Synthetic-data notebooks and the 12-oscillator propagation explorer |
| [Reservoir computing](https://github.com/D2718281828nis/ML-Reservoir_Computing) | `a623dc837a4d933c250924f2989743f4852f42d2` | 2026-10-28 | Forecasting, recurrent dynamics and control-theory explainer |
| [Transformers](https://github.com/D2718281828nis/ML-Transformers) | `6cb8ad9a0b7fdeaed68daf7b199bb14fe780a6cf` | 2026-12-11 | Full GPT-2 forward pass and autoencoder/forecasting explainers |
| [BioMedAI](https://github.com/D2718281828nis/BioMedAI) | `f3fc84029f5b8b111406ed18fb21f77de2f47eac` | 2026-10-28 | Biomedical notebook topics |
| [When-and-where labs](https://github.com/D2718281828nis/Educational-Live-Demo) | `2829b78568e3dfe651426456d984951aac8d839b` | 2026-12-11 | Methods, pipeline, object–event graphs and decision layer |
| [sEEG + MRI lab](https://github.com/D2718281828nis/BioMedAI-sEEG-core-of-epilepsy) | `5fb32376da99582a74cbfe747050900ab3a7a02b` | 2026-12-11 | Precomputed sEEG/MRI results and in-browser GCN training |
| [Wavelet Lab](https://github.com/D2718281828nis/Math-Wavelets_fundamentals) | `15b757fb30c34d738d5a5e3ba4d5891c65c55414` | 2026-12-11 | DFT, CWT, DWT and fuzzy wavelets |
| [Neural ODE explorer](https://github.com/D2718281828nis/neuro-GAT-Kuramoto-NeuroODE) | `0105aecb9b8ce3d565bb674f942eb4272309fa18` | 2026-12-11 | Neural ODE explainer and Kuramoto graph model |
| [Fuzzy fundamentals](https://github.com/D2718281828nis/Fuzzy-fundamentals) | `4f605c6e9644c394910fd017701da7f9f33f82f5` | 2026-12-11 | Membership functions, ANFIS and FNN vs MLP |
| [Overlay clustering](https://github.com/D2718281828nis/ML-overlay-problem) | `c290590ab76e5c61d77a696f7201673687927e43` | 2026-12-11 | Added hyperbolic GCN and structural fuzzy methods |
| [LLM agents](https://github.com/D2718281828nis/LLM_AI_agents) | `eb460d33108b5ea279c148b9f15cce891caf871e` | 2026-12-11 | Course page, looped LLM section and Russian version |

The figures are original method schematics, not experimental plots or measured results. Repository descriptions and documented verification capabilities are attributed to their sources; this portfolio task did not execute the source projects' scientific experiments. In particular, synthetic EVT examples are educational, dependence graphs do not prove causality, and no clinical performance claim is made.

## Assets and metadata

`assets/fonts/` contains Latin/Cyrillic subsets of the Inter and Manrope variable fonts from the official [Google Fonts repository](https://github.com/google/fonts). Each font's SIL Open Font License is included alongside it. Fallbacks use system sans-serif fonts.

The favicon, profile portrait, diagrams and 1200×630 social preview are local assets. Canonical, Open Graph and Twitter metadata use `https://ai-is-out-there.github.io/`; update those URLs, `robots.txt` and `sitemap.xml` together if the publishing domain changes.
