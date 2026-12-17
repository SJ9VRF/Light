# LIGHT — The Agentic Operating System for Invention & Intellectual Property
Aura Yavary | Independent prototype | Release 2.0.0 | December 2026

## Run
Open `dist/index.html` in a desktop browser. No installation, API, account, server or internet is required for the core analysis. Internet is needed only to follow source links. All input stays in the browser; there is no app-side storage or backend. Do not enter confidential inventions.

## Explore
1. Edit technical features (one per line).
2. Choose the three curated published US patent documents, or add a public excerpt and its ID, title, optional HTTPS URL and date.
3. Optionally filter by publication date. Undated and later records are excluded when a cutoff is selected.
4. Run an evidence audit; inspect exact normalized term coverage, matched and missing terms, matching text, potential negation and review questions.
5. Deselect a reference and rerun to observe sensitivity. Reset restores the example. Export a complete JSON record with inputs, source metadata, results, exclusions and limitations.

## Architecture
The four named stages are deterministic software routines: Analyst validates and normalizes feature and source inputs; Skeptic compares normalized terms and locates matching supplied text; Judge classifies lexical coverage and flags remaining questions; Aggregator ranks selected references and builds the export. These are not four independent LLM agents. No model API is a dependency.

## Data and evaluation
All curated text is a paraphrase of published patent documents; source links and publication dates are included. Source titles also participate in term matching. The corpus is deliberately tiny and non-exhaustive. A reference cutoff is not a legal prior-art date analysis. No model reasoning, comprehensive novelty determination, claim entailment, patentability, infringement or freedom-to-operate conclusions are provided. User-added text and dates are unverified. Reference ranking is descriptive, not a confidence measure. Negation flag is heuristic, not syntactic entailment.

- US20240001540A1, 2024-01-04, Claim 1: https://patents.google.com/patent/US20240001540A1/en
- US20260200103A1, 2026-07-16, Description: https://patents.google.com/patent/US20260200103A1/en
- US20260183954A1, 2026-07-02, Abstract: https://patents.google.com/patent/US20260183954A1/en

## Tests
Optional developer tests require only Node.js: `node --test tests/engine.test.cjs`. No installation is required to use the demo. Tests validate input handling, deterministic scoring, reference selection, custom evidence, publication cutoff, provenance, missing terms, negation flags and exact sample matrix.

## Future work
Planned development: broader patent retrieval, claim-level evidence matching, semantic comparison, invention disclosure workflows and structured IP review reports. The presented release does not claim these capabilities. This release does not establish earlier development history. Independent prototype; no employer or OpenAI endorsement.
