# Checkout QA Lab

An interactive web app for **Class 4: Test Case Design + Test Types & Levels**.
Students test a realistic e-commerce checkout flow (cart → coupon → shipping →
mock payment → confirmation) instead of an easy login form, then practice
core test design skills and write 20 real test cases against the app's own
business rules.

Live at: `https://<your-username>.github.io/<your-repo>/` once hosted (see below).

## What's inside

Single file, no build step, no backend:

- `index.html` — the entire app (React 18 + Babel Standalone loaded from CDN,
  compiled in-browser). All styling is embedded `<style>`; all logic is in one
  `<script type="text/babel">` block, organized into commented sections.

## How to run it locally

You don't need Node, npm, or a build step. Because the browser compiles the
JSX itself via Babel Standalone, you only need to serve the HTML file:

**Option A — just open it**
Double-click `index.html`. It works directly in the browser in most cases.

**Option B — local server (recommended, avoids occasional browser file:// restrictions)**
```bash
cd checkout-qa-lab
python3 -m http.server 8000
# then open http://localhost:8000
```
or, if you have Node installed:
```bash
npx serve .
```

## How to host it on GitHub Pages

1. Create a new GitHub repo (or use an existing one for your course site).
2. Add `index.html` (and this `README.md`) to the repo root — or to a
   subfolder like `/class-4/` if it's living alongside other class kits.
3. Push to GitHub.
4. In the repo: **Settings → Pages → Source** → select the branch (usually
   `main`) and the folder (`/root` or `/class-4`, whichever you used).
5. GitHub gives you a live URL in a minute or two — that's what you share
   with students.

No build step, no `npm install`, no CI needed — GitHub Pages serves the raw
HTML file as-is.

## Explanation of the main components (for teaching / editing)

Everything lives in `index.html`, in this order:

| Section | What it does |
|---|---|
| **Data** (`PRODUCTS`, `COUPONS`, `REQUIREMENTS`, `HINTS`, `PN_SCENARIOS`, `EP_ITEMS`, `TYPE_DEFS`, `SAMPLE_TEST_CASES`) | Every business rule and every quiz/activity answer key lives here as plain data. If you want to change a rule (e.g. a different coupon code or minimum), edit it here — nothing else needs to change. |
| **Shared UI pieces** (`Pill`, `StatusPill`, `ProgressBar`, `Toast`) | Small reusable visual components used throughout the app. |
| **`ConsoleStrip`** | The "signature" element — the always-visible bar under the header showing live progress toward the 20-test-case Final Challenge, styled like a CI test-runner summary line. |
| **`HomeSection`** | Stage 1 — lesson intro and learning goals. |
| **`RequirementsSection`** | Stage 2 — collapsible rule blocks pulled straight from the `REQUIREMENTS` data. |
| **`SimulatorSection`** | Stage 3 — the actual working checkout flow (cart → shipping → payment → confirmation), with every rule from the spec enforced live. This is the biggest component; it's organized cart state → coupon logic → shipping validation → payment validation → order placement, in that order. |
| **`PracticeSection`** and its four activity components (`PositiveNegativeActivity`, `BoundaryValueActivity`, `EquivalencePartitioningActivity`, `TestTypeMatchingActivity`) | Stage 4 — the four graded drills, each with instant feedback. |
| **`validateTestCase`** | The feedback engine. Checks a draft test case for vagueness, missing steps/data, missing area, unclear titles, and type/scenario mismatches — this is what powers the warnings students see in the Builder. |
| **`TestCaseForm`**, **`ChallengeProgress`**, **`BuilderSection`** | Stage 5 — the guided test case builder, the Final Challenge progress panel (with the exact 4/6/4/3/1/1/1 breakdown), the hint button, CSV export, and "Load Sample Test Cases" for instructor demos. |
| **`App`** | Root component. Owns the pipeline navigation, the shared `testCases` state (so the console strip and Builder stay in sync), and the toast notification queue. |

## Notes for instructors

- **`testCases` state lives in `App`**, not in `BuilderSection` — so if you
  ever want the console strip's live count to reflect challenge progress from
  anywhere else in the app, that's already wired up.
- **"Load Sample Test Cases"** in the Builder appends 8 pre-written strong
  test cases (valid checkout, empty cart, quantity boundaries, invalid ZIP/
  email, declined card, and a regression case) without duplicating IDs if
  clicked more than once — safe to demo live.
- **Test card numbers** are fixed in the data, matching your spec exactly:
  `4111111111111111` → success, `4000000000000002` → declined, any other
  valid 16-digit number → "Unsupported test card."
- Everything resets on page refresh (local state only, no `localStorage`) —
  if you'd like autosave like the Class 3 lab, that's a small, contained
  addition to `App` (persist `testCases` on change, hydrate on load) and I'm
  happy to add it.
