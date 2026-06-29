# Synthetic Banking Data Studio

Describe a bank or credit-union client in plain English and get back a realistic,
internally-consistent **synthetic test dataset** — parties, accounts, and transactions
that reconcile — without writing code or filing a ticket with an engineer.

It's built for the person who knows the *client*, not the schema: an implementation
consultant configuring a new core-banking client and needing representative test data
that exercises the right edge cases (overdrafts, large wires, dormant accounts, joint
ownership, and so on).

## The one idea that matters

**The LLM is used only to turn fuzzy language into a structured request — never to
generate data.** All bulk data is produced by a deterministic, seeded TypeScript engine.

That split is deliberate:

- **LLM (Claude):** reads the prose and emits a small, validated *generation spec*
  (institution type, products, customer count, date window, transaction mix, edge cases,
  thresholds). It also explains, in plain language, what it assumed.
- **Deterministic engine:** given that spec + a seed, generates every row. Balances
  reconcile to the cent, foreign keys resolve, dates stay coherent, and every requested
  edge case is verified present *before you see the data*.

Language models are good at interpretation and unreliable at arithmetic over thousands of
rows. So interpretation is the only place one is used; correctness lives entirely in code.

## How it works

Three stages, one surface (no page reloads; the browser back button works):

1. **Describe** — type a plain-language description, click a preset, or hit **Try a sample**.
2. **Review & edit** — the interpreted request is shown as an editable artifact. Every
   field is tagged **stated** (it came from your words) or **assumed** (a default the tool
   chose, with the reason on hover). Edit anything inline; the size estimate and the
   exported JSON update live. Power-user distribution knobs live behind an *Advanced*
   disclosure.
3. **Dataset** — generate, then inspect. A KPI bar, a reconciled badge, and a **Test
   scenarios** panel that turns each requested edge case into a one-click filter ("Large
   wires ≥ $50,000 — 7 transactions → show me exactly those"). Export the full bundle.

If the description is unparseable, the tool says so (a low-confidence banner) instead of
silently inventing a configuration.

## What the generated data guarantees

Validated on every run, and asserted by the smoke test:

- **Reconciliation** — each account's closing balance equals its opening balance plus the
  sum of its transactions (integer-cents math; no float drift).
- **Referential integrity** — every transaction points at a real account and party.
- **Coherent dates** — postings fall within account lifecycles and the requested window;
  posting date ≥ effective date except for explicitly backdated entries.
- **Per-product consistency** — interest rates, limits, and balances match the product.
- **Requested edge cases present** — and counted, so the UI and the validation report
  agree.
- **Synthetic, deliberately-invalid PII** — SSNs use area `666`, EINs use prefix `00`,
  routing numbers are checksum-valid but fake. Nothing here is real.

## Exports

The download bundle (each file stamped with a run id + date) contains:

- `parties.csv`, `accounts.csv`, `transactions.csv` — tables, money in decimal dollars.
- `dataset.json` — the canonical export, money in integer cents (round-trips exactly).
- `DATA_DICTIONARY.md` — every column, its meaning, and enum values.
- `VALIDATION_REPORT.md` — each integrity / edge-case check, the counts verified, and a
  sample of the actual rows behind each claim.
- `README.txt` — a manifest plus the synthetic-PII note.

A request can also be exported as JSON or shared via a link that encodes it.

## Architecture

Next.js (App Router) + React + TypeScript + Tailwind CSS.

```
src/
  app/
    page.tsx                 # mounts the studio
    api/interpret/route.ts   # the ONLY server-side LLM touchpoint
  components/                # Studio (state machine) + the three stages, data grid
  lib/
    domain/                  # types, the zod generation spec, money, presets
    interpret/               # NL -> spec: Claude (llm.ts) + heuristic fallback + merge
    generate/                # the deterministic, seeded engine (parties/accounts/txns)
    validate/                # reconciliation, FK, dates, edge-case presence
    export/                  # CSV / JSON / data dictionary / validation report
    summary.ts, share.ts
scripts/smoke.ts             # runs realistic inputs end-to-end and asserts on them
```

- **No API key required to run.** With no `ANTHROPIC_API_KEY` set, a built-in deterministic
  keyword/number interpreter takes over and the app still generates, validates, and exports
  end-to-end. The key only upgrades the interpretation step.
- **Generation runs in the browser**, so no dataset leaves the page; only the short prose
  description is sent to the interpret route.

## Assumptions

- No access to a real core-banking export schema, so the data models a credible generic
  community-bank / credit-union product set, transaction taxonomy, and export shape. These
  are surfaced in-product and easy to change.
- Dataset size is capped for browser performance; the request notes when a cap was applied.
- In-progress requests persist to `localStorage`; there is no multi-user state or accounts.

## Local development

Requires Node 18+.

```bash
npm install
npm run dev          # http://localhost:3000
```

Optional — enable the Claude interpreter:

```bash
cp .env.example .env.local
# then set ANTHROPIC_API_KEY=... in .env.local
```

Without it, the app runs in keyword mode (the header shows the current mode).

Other scripts:

```bash
npm run build        # production build
npm run typecheck    # tsc --noEmit
npm run lint         # eslint
npm run smoke        # generate + validate + export three realistic inputs, with assertions
```

## Deployment

Deploys cleanly to any Next.js host (e.g. Vercel) as a standard App Router project. Set
`ANTHROPIC_API_KEY` in the host's environment variables to enable the LLM interpreter;
without it the deployed app runs in keyword mode.
