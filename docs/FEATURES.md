# Features

The things Datalabs does today, and the things it's designed to do well.

## Runtime

- **Python in the browser** via Pyodide (WebAssembly).
- **R in the browser** via WebR (WebAssembly).
- Pre-loaded scientific stack: `pandas`, `numpy`, `matplotlib`,
  `scikit-learn`, `scipy`, `statsmodels`.
- Isolated per-notebook sessions with persistent globals.
- Sub-second cold start after the first visit (service-worker cached).
- Output capture for stdout, stderr, matplotlib figures, and DataFrame
  tables — all rendered inline.

## Lessons

- **Four-stage structure** for every lesson:
  1. **Scenario** — the real-world problem and its motivation.
  2. **Walk-through** — annotated solution in runnable blocks with
     predict-then-run prompts.
  3. **Practice** — your turn, with a scaffolded prompt and hidden
     solution.
  4. **Wrap-up** — key takeaways and a one-paragraph summary.
- **Hypothesis formation** with H₀/H₁ multiple-choice feedback.
- **Gated progression** — next stage unlocks when the prior one runs
  cleanly.
- **Dual-language** — flagship lessons have Python *and* R versions with
  identical scenarios and parity output.
- **Scientific-method spine** — scenario → hypothesis → test →
  interpretation, the loop working scientists actually use.

## Notebooks

- Monaco-based editor with syntax highlighting for Python and R.
- Cell-based execution with persistent session state.
- Inline output: text, tables, images, errors.
- Markdown cells for notes.
- Local autosave — notebooks survive refreshes.

## Datasets

- Curated real-world datasets bundled into the virtual filesystem:
  Iris, Advertising, Housing, Titanic, Patients, Climate, and more.
- Drag-in CSV upload — stays entirely on your device.
- Dataset preview with row/column counts and a first-few-rows sample.
- Same datasets available from both Python (`pd.read_csv`) and R
  (`read.csv`).

## Tracks & courses

- **Statistical Modeling (ISL with Python)** — the ISLR/ISLP curriculum
  as a runnable track: linear regression, multiple regression,
  classification, resampling, model selection, tree-based methods.
- **Foundations** — intro to Python for data, intro to pandas, intro to
  visualisation.
- **R flagship** — the same core concepts in R for learners coming from
  statistics backgrounds.

## Dashboard

- Per-user overview: recent activity, lesson progress, saved notebooks.
- Pick-up-where-you-left-off on any lesson.
- Cohort view (classroom tier): per-student progress at a glance.

## Marketing & onboarding

- Landing site with live mini-notebook preview.
- Sign-up and log-in flows.
- Pricing and FAQ.
- `.edu` verification for free Pro seats.

## Privacy

- User code runs on the user's machine.
- Uploaded datasets never leave the device.
- No third-party analytics beacons in the runtime.
- No compute minutes on the platform's bill.
