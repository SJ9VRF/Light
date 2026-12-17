# LIGHT — The Agentic Operating System for Invention & Intellectual Property
**Interface release 3.4 | December 2026 | Aura Yavary, Inventor & Founder**
Contact: auraarefehy@gmail.com · Repository: https://github.com/SJ9VRF/Light

An interactive end-to-end **patent lifecycle prototype** for a hypothetical robotic gripper. It combines a curated patent evidence audit, editable case artifacts, review gates, simulated prosecution and post-grant asset/economics workflows. It runs entirely in the browser, with no API, installation, account, server or dependency downloads.

## Run
Open `index.html` in a browser. Press **Run sample lifecycle** to populate all 24 artifacts. Choose any stage in the left rail, inspect its output, or edit its inputs. Changes invalidate downstream outputs and approvals; the previous outputs are archived. Run the stage again and follow the next-stage controls. Five mock approval gates emulate review before sensitive actions. Export JSON or a Markdown dossier. Reset starts a new fictional sample case. Local storage is browser-specific and not a secure vault; use only public or synthetic information.

## Coverage
| Area | Connected stages |
|---|---|
| Invention | discovery, disclosure, feature decomposition |
| Intelligence | prior-art review set, term overlap, novelty questions, inventive-step questions, patentability triage |
| Patent engineering | strategy, claim draft, specification draft |
| Filing & examination (simulated) | filing package, publication/docket, office action, response/amendment, outcome |
| IP management | portfolio/family, monitoring supplied text, FTO questions |
| IP economics | present-value scenarios, licensing/commercialization |
| Post-grant | maintenance/expiry schedule, follow-on inventions |
| Governance | lifecycle audit and export |

## Technical architecture
- `evidence.js`: deterministic normalized-token matching, source metadata, feature/reference matrix, review flags and evidence ranking. Three curated publications; add public text, source links and optional date filter. Neither overlap nor non-match is a patent law conclusion.
- `engine.js`: 24 stage functions with predecessor dependencies and explicit mock approvals; editable inputs, revision history, invalidation, outcome branching, hypothetical DCF calculation, JSON and Markdown export.
- `app.js`: browser interface, inputs, persistence, audit trail, accessible controls.
- `tests/`: Node.js built-in test suite, 56 tests (24 evidence, 32 lifecycle).
Run software tests with Node.js 18+ if you choose to develop the code: `node --test tests/*.test.cjs`. The demo itself does not need Node.js.

## Sources and boundaries
Curated paraphrases of public patent records:
- https://patents.google.com/patent/US20240001540A1/en
- https://patents.google.com/patent/US20260200103A1/en
- https://patents.google.com/patent/US20260183954A1/en

General process references:
- https://www.uspto.gov/patents/basics/patent-process-overview
- https://www.uspto.gov/patents/basics/apply
- https://www.wipo.int/en/web/pct-system/faqs/faqs
- https://www.uspto.gov/learning-and-resources/fees-and-payment/fees-payments-faqs

The agent roles are deterministic and local, not autonomous LLM agents. No live comprehensive patent search, claim-level semantic analysis, legal opinion, official submissions, examination, grant, infringement determination, deadline/fee calculation service, or live monitoring. All example financial values are hypothetical, not a market valuation or investment recommendation. The illustrated US/PCT path is a demonstration, not jurisdiction-specific legal advice. Real work requires verified retrieval, professional review, security and permissions. No affiliation or endorsement is implied.

## Publish from your GitHub repository
1. Open https://github.com/SJ9VRF/Light. Extract the GitHub Pages-ready ZIP locally. Upload its **contents**, not the ZIP file or a containing directory, to the root of the repository (preserve index.html and scripts together).
2. Commit the changes to the chosen branch (e.g. main). Go to Settings > Pages and choose Deploy from a branch, select the branch holding the files and /(root), then Save. If the repository is private, check whether your plan permits Pages publication.
3. Wait for Pages to report the deployment; use its actual public URL. A likely project URL is https://sj9vrf.github.io/Light/; it is not a verified live URL until GitHub confirms it.
4. Open the URL in a private window: run the sample, check 24/24, inspect evidence/claims/office action, export an audit. Use the confirmed URL in the meetup form. The repository link is distinct from the website.

The files in this release are intended for the founder's review and repository; no software license is asserted on the founder's behalf.

### Interface release 3.1
Redesigned responsive landing page and separate full-screen workspace, compact navigation by lifecycle group, and five genuine demo shortcuts. Launch preserves an existing local case; explicit Run sample lifecycle is the replace operation. The v3.0.0 deterministic engine and its 56 tests are unchanged. The hero photograph is an AI-generated illustration of the fictional sample invention, not evidence of a manufactured device.

### Interface release 3.2
Restored the original LIGHT gold identity (#E8C77D), preserving the redesigned landing page, layout and all 24 stages. Darker gold is used for text on white to preserve contrast. The engine, sample data and test suite are unchanged.

## Presentation mode
Open the website or index.html, then choose Start 2-minute walkthrough. Use Previous output and Next output to explore the five computed sample outputs; the final button opens the full case workspace. No API, installation, sign-in or external requests are needed to run.

## Deploy on GitHub Pages
Upload the contents of this ZIP to the repository root. Enable Pages from the main branch, root folder. Run tests with `node --test tests/*.cjs`.
