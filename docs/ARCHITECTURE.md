# Architecture

A high-level view of how Datalabs runs. This document is written for
technical readers evaluating the platform — it does not describe internal
code layout.

## Design principles

1. **The user's machine is the compute.** Code is executed on the device,
   not on a server. This keeps data private, eliminates per-minute compute
   billing, and lets sessions survive refreshes and tab restarts.
2. **A lesson is a notebook with guard rails.** Interactive lessons and
   free-form notebooks share the same runtime, the same editor, and the
   same output pipeline. Lessons add structure (stages, gates, expected
   output); notebooks remove it.
3. **Zero-install for learners.** Anything that can be shipped as a
   static asset is shipped as a static asset. The service worker caches
   the runtime so second visits are effectively offline.
4. **Real stacks, not toy stacks.** Python is CPython via Pyodide; R is
   WebR. The packages learners use are the packages working scientists
   use — same APIs, same semantics.

## Execution model

### Python

- Runtime: **Pyodide** (CPython compiled to WebAssembly).
- Pre-loaded at first boot: `pandas`, `numpy`, `matplotlib`,
  `scikit-learn`, `scipy`, `statsmodels`.
- Each notebook or lesson gets an **isolated session**, keyed by id, so
  globals do not leak across tabs or across the same user's different
  notebooks.
- Output capture: stdout and stderr are captured per cell; matplotlib
  figures are serialized to base64 PNG and rendered inline; pandas
  DataFrames are captured as structured tables rather than text.
- A small bridge between JavaScript and Python surfaces these results in
  a format the UI can render as cells, tables, or images.

### R

- Runtime: **WebR** (R compiled to WebAssembly), loaded on demand when a
  user opens an R lesson or notebook.
- Output and figures are captured using R's shelter/capture machinery so
  the host page cannot observe session globals and vice-versa.
- The same dataset files present in the Python virtual filesystem are
  mirrored into the R session so lessons work across both languages
  without rewriting fixtures.

### Shared in-browser filesystem

Curated datasets (iris, advertising, housing, and more) are materialised
into the WebAssembly virtual filesystem at session start. Lessons can
call `pd.read_csv("iris.csv")` or `read.csv("iris.csv")` without any
network round-trip. User-uploaded CSVs are written to the same virtual
filesystem and **never leave the device**.

## Cross-origin isolation

Pyodide and WebR rely on `SharedArrayBuffer` for threading and memory.
That requires the page to be served with cross-origin isolation headers
(`Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy`).
Datalabs ships with these headers on every route, which also means
external scripts and fonts must be loaded with appropriate CORS policies.

## Lesson engine

Lessons are data-driven: each lesson is a declarative record with
metadata (scenario, learning objectives, difficulty), stages
(scenario, walk-through, practice, wrap-up), and per-stage steps. A step
can contain prose, a code block with starter code, an expected output
signature, and a solution the user can reveal. The renderer composes
these records into the four-stage lesson view, wires the editor up to
the shared session, and checks outputs against expected results.

This separation means authoring a lesson does not require touching UI
code — it is a content-editing task.

## Client application

- **Framework** — Next.js (App Router), React, TypeScript.
- **Styling** — Tailwind CSS with a custom design-system palette.
- **Editor** — Monaco Editor, configured with Python and R language
  support.
- **Motion** — Framer Motion for the marketing site and micro-interactions.
- **Icons** — Lucide.

## What is *not* in the browser

- Account management, billing, and long-term storage will live behind a
  thin cloud service. The runtime does not depend on this service, so
  the free tier can function entirely offline after first load.
- Classroom features (cohort progress, submission review) require the
  cloud service; they are opt-in for paid tiers.

## Security posture

- **Execution sandbox.** User code runs inside the WebAssembly runtime,
  which is itself sandboxed by the browser. The host page has no direct
  access to the interpreter state except via the explicit bridge.
- **No data exfiltration.** The runtime has no network primitives that
  escape the origin, and user-uploaded datasets are written only to the
  virtual filesystem.
- **Secrets.** Datalabs does not prompt for, display, or store
  third-party secrets. If you paste an API key into a notebook, that key
  stays on your device.
- **Disclosure.** Report vulnerabilities privately to
  `security@datalabs.dev`.
