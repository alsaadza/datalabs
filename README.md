<div align="center">
  <img src="docs/assets/logo.png" alt="Datalabs" width="120" />

  <h1>Datalabs</h1>



<h1>For DSC-4900</h1>
<p>
    <strong>This section is human written for Dr. Davis's class. Dr. Davis, if you are reading this, anything after this section is AI Slop which you may also read, but this part is human written. You've been such an awesome professor! Probably one of my favorite professors and I'm not kidding ;)</strong>
  </p>


<p>
    <strong>Advanced Topics Covered:</strong>
  </p>

- Database Creation (Amazon RDS, S3 Buckets)
- Online Database / API Query code (Amazon RDS, S3 Buckets)
- Amazon Web Services (See Poster!)
- Simple Website Creation (I don't know if I would call it simple, but it's a website!)
- Interactive Visualization (Python libraries that support interactivity)
- Linear Model (Covered lesson)
- K-Nearest Neighbors (KNN) (Covered lesson, see classification)
- Cross Validation (Covered lesson, see Validation


<p>
    <strong>..now the meat and potatoes of DataLabs!</strong>
  </p>
  <p>
I uploaded a modified version of 'Datalabs", a non dockerized version that just requires a local server, though there is no access to a database. That way, you don't have to go through all the rigoramole of testing this. I would asking an LLM-based IDE to host it for you.
  </p>

  <p>
Username: test@test.com
Password: Zain20040!
  </p>


  <p>
Datalabs focuses on certain components of data science. As of now, to make it easy for you, I've only included content that I have learned from your classes. After signing in, click on the "lessons" module on the left sidebar.

Here's a really short overview:

  <p>
    <strong>Pandas</strong>
  </p>
  
  </p>
  It's really a very simple, but common data structure in Python. It uses whats called Series and Dataframes. Series are one-dimensional data structures, and DataFrames are two-dimensional (like a table, or an Excel file). This module is pretty much what you'd expect from a DSC 1010 class.
  <p>
  <p>
  
  </p>
  
  

  <p>
    <strong>Statistical Modeling with ISL</strong>
  </p>
  
  </p>
  Oh, I remember this book! It's the same one we used in Statistical Modeling. We did examples with these variables: Per market spend across TV, Radio, and Newspaper (thousands of $) and the resulting Sales (thousands of units). 
  
  <p>
  <p>
  There are Flexible models: low bias, high variance (overfitting) and Rigid models: high bias, low variance (underfitting)
  <p>
  Well, there is no correct answer here and this is where context matters. A confusion matrix really matters because you determine which results will lead to the best conclusion! (True Positive, False Positive, Predicted False, False Negative, and True Negative).
  </p>






   <p>
    <strong>Validation</strong>
  </p>
  
  </p>
You obviously want to verify how well a model generalizes to unseen data. This module goes over how to use just that. For now, it just focuses on cross-validation.
  
  <p>
  <p>
  These are data visualization libraries on Python. The module goes over how to use them.
  <p>
  </p>


   <p>
    <strong>..and a lot more!</strong>
  </p>
  

  
  

---

  <p>
    <strong>Learn data science the way it's actually practiced.</strong>
  </p>

  <p>
    Datalabs drops you into real problems with generated datasets, walks you
    through the scientific method step by step, and lets you actually run
    the code — Python and R — right in your browser.
  </p>

  <p>
    <em>AI-simulated scenarios.</em>
  </p>
</div>

---

## About this repository

This repository holds the **public documentation** for Datalabs — product
overview, architecture notes, feature list, and roadmap. The application
source code is not hosted here.

If you are looking to try the product, visit the live app (link to be
added when the public beta opens). If you are evaluating Datalabs for
classroom or institutional use, see [Contact](#contact) below.

---

## What Datalabs is

Datalabs is an interactive, browser-based data-science learning platform.
It is built around a single idea: **you don't learn statistics or machine
learning by reading about it — you learn by running the code, breaking it,
and running it again.**

Every lesson opens with a real-world scenario — a fertilizer trial, an
ad-spend question, a patient cohort — and walks you through the same loop
a working scientist uses:

1. **Pick a scenario** — a realistic problem with a generated dataset.
2. **Form a hypothesis** — write your guess, then work out H₀ and H₁.
3. **Run the analysis** — explained code blocks with predict-then-run
   prompts; variables persist across cells, like a real notebook.
4. **Interpret & conclude** — read the numbers, pick the right
   interpretation, walk away with a summary you can use.

The runtime is Python *and* R, compiled to WebAssembly and running
entirely on your machine. There is no backend kernel, no conda setup, no
"cannot import name" on the commute to class.

---

## What makes it different

- **Instant runtime.** Python and R boot in the browser via WebAssembly.
  `pandas`, `numpy`, `scikit-learn`, `matplotlib` — pre-loaded and ready
  in under a second.
- **Real datasets.** Curated real-world data — housing, patients,
  climate, ad-spend. Drag in your own CSV; it never leaves your machine.
- **Zero servers.** Everything runs client-side. Your work stays private,
  your session survives refreshes, and nothing is billed per
  compute-minute.
- **Scientific method built in.** Every lesson follows
  scenario → hypothesis → H₀/H₁ → test → interpretation — the exact loop
  working data scientists use.
- **AI-simulated scenarios.** Datasets are generated on demand with real
  statistical structure, so you can practice the same test with a
  different story every time.
- **Live code walk-throughs.** Solutions split into explained blocks with
  predict-then-run prompts. Variables persist across blocks — just like
  a real notebook.

---

## Who it's for

| | |
|---|---|
| **Students** | Learn on any laptop. No root access, no conda, no dependency hell. Open a library browser, load the Titanic set, have a classifier running before the printer queue clears. |
| **Engineers** | Prototype in seconds. You ship Go or Rust in prod and touch a notebook once a quarter. Fastest path from *"hmm, is that true?"* to a matplotlib figure you can screenshot into the PR. |
| **Teachers** | Skip the setup lab. Thirty people, twenty-nine different laptops, the first lab is always the setup lab. No more pip emails — just homework emails. |

---

## How it runs in the browser

Datalabs uses WebAssembly ports of the scientific-Python and R stacks to
execute user code directly in the browser tab. Nothing is shipped off
the device for execution.

- **Python** — Pyodide (WebAssembly). pandas, numpy, matplotlib,
  scikit-learn, scipy are pre-loaded. Each notebook gets its own isolated
  session, with stdout, stderr, matplotlib figures, and DataFrame tables
  captured and rendered inline.
- **R** — WebR (WebAssembly). Each R session uses a sheltered environment
  so output and plots can be captured without leaking globals across
  notebooks.
- **Datasets** — A curated set of CSVs (iris, advertising, housing, and
  more) is written into the virtual filesystem so lessons can
  `pd.read_csv("iris.csv")` with zero setup. Your own uploads stay
  entirely on-device.

More detail in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Surface area

| Area | What it does |
|---|---|
| **Landing** | Marketing site — product overview, pricing, FAQ. |
| **Lessons** | Guided, four-stage interactive lessons. Scenario → walk-through → practice → wrap-up. |
| **Notebooks** | Free-form code notebooks with a Monaco editor, Python + R kernels, persistent sessions. |
| **Datasets** | Browse curated datasets, preview rows, drop in your own CSV. |
| **Dashboard** | Personal home: recent activity, lesson progress, saved notebooks. |

See [`docs/FEATURES.md`](docs/FEATURES.md) for the full list.

---

## Pricing (planned)

| Tier | Who it's for | Summary |
|---|---|---|
| **Free** | Curious learners | Full runtime, curated datasets, unlimited local notebooks. |
| **Pro** | Students & working practitioners | Cloud sync, larger dataset uploads, extra lessons. |
| **Classroom** | Teachers & institutions | Seat management, cohort progress, admin tools. |

Students with a `.edu` address get a free Pro seat. Compute is billed per
session, not per minute — because compute is on your machine.

---

## Roadmap

See [`docs/ROADMAP.md`](docs/ROADMAP.md) for the current public roadmap.

Highlights in flight:
- Expanded ISL-in-Python course track
- R flagship course parity with Python
- Shareable notebook snapshots
- Classroom cohort dashboards

---

## Status

Datalabs is in **private beta** through Spring 2026. The public beta
opens later this year. If you want early access — as a student, an
educator, or a design partner — please reach out.

---

## Contact

- General — `hello@datalabs.dev`
- Educators & institutions — `schools@datalabs.dev`
- Press & partnerships — `press@datalabs.dev`
- Security — `security@datalabs.dev`

---

<div align="center">
  <sub>© 2026 Datalabs. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
</div>
