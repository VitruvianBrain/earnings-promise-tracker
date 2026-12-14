# Earnings Promise Tracker — an AI skill for Indian market filings

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![standard](https://img.shields.io/badge/standard-source%20first-111111)](./documentation/the-standard.md)
[![docs](https://img.shields.io/badge/docs-documentation%2F-0EA5E9)](./documentation/quickstart.md)

> **Compare what Indian-listed management promised on earnings calls with what they later delivered — source transcripts only.**

Generic chat invents numbers, buries red flags, and drifts into soft advice. This skill locks the agent to: **official document only → cite every figure → weak points first → no verdict.**

**Author:** Abhilash Rathod — trade surveillance and compliance, NISM PGDM (Securities Markets) · [abhilashrathod.com](https://abhilashrathod.com)

---

## About

**Earnings Promise Tracker** is an [Agent Skill](https://github.com/vercel-labs/skills) that builds a **promise-versus-delivery** scorecard from Indian listed-company **earnings call transcripts** (and related investor presentations you attach).

### Problem it solves
Models casually “remember” what management said last year, or invent guidance. This skill forces every promise and every later outcome back onto the attached transcripts, with clear marks for kept / missed / unclear.

### What this repo is
- One runnable skill: [`skills/earnings-promise-tracker/SKILL.md`](./skills/earnings-promise-tracker/SKILL.md)
- Procedure: source transcripts only → extract measurable promises → match later calls/results language → scorecard with citations → **no investment verdict**
- Worked example (multi-call chain) under [`examples/`](./examples/)
- Shared Market Skills rules in [`shared/`](./shared/)

### Who it is for
Readers who track management credibility over time for learning or personal diligence. Educational only. Author is not a SEBI-registered RA or IA. Personal project — not related to any employer.

### What you should attach
Official transcript PDFs or text (and presentations if used). Prefer a sequence of calls, not a single quarter in isolation.

### Install
```bash
npx skills add VitruvianBrain/earnings-promise-tracker
```
Then restart the agent, attach the transcripts, and run `/earnings-promise-tracker`.

Part of the **Market Skills** set (six separate repos, same standard). See sibling links below.

## What you give / what you get

| Give it | You get |
|---|---|
| Earnings call transcripts / investor presentations | Promise-vs-delivery scorecard with citations |

Runnable skill: [`skills/earnings-promise-tracker/SKILL.md`](./skills/earnings-promise-tracker/SKILL.md) · Worked example: [`examples/earnings-promise-tracker.md`](./examples/earnings-promise-tracker.md)

---

## Install

```bash
npx skills add VitruvianBrain/earnings-promise-tracker
```

From a clone: `bash tools/install-skill.sh`

Then restart the agent, attach the official PDF, and run `/earnings-promise-tracker` (or ask it to use **earnings-promise-tracker**).

Claude.ai: zip `skills/earnings-promise-tracker` → Settings → Capabilities → Skills → upload.

Full paths: **[documentation/install.md](./documentation/install.md)**.

---

## Quickstart

```text
1. npx skills add VitruvianBrain/earnings-promise-tracker
2. Attach the official filing
3. /earnings-promise-tracker
4. Spot-check one cited page
```

More: **[documentation/quickstart.md](./documentation/quickstart.md)**.

---

## How it works

1. **Gate** — refuse news blogs and wrong document types.
2. **Read** — only the attached / official source.
3. **Cite** — page or paragraph; label calculations.
4. **Surface risk first.**
5. **No verdict** — educational disclaimer last.

Deep dive: [how-it-works.md](./documentation/how-it-works.md) · [when-to-use.md](./documentation/when-to-use.md) · [the-standard.md](./documentation/the-standard.md)

---

## The standard

1. **Source first** — official document only. No figures from memory.
2. **Cited** — page or paragraph on every number.
3. **Weak points first** — flags and status before the story.
4. **No verdict** — no buy / sell / subscribe / tender / switch; no price targets.
5. **Plain words** — each term explained once, in time order.
6. **Check, not error** — mismatches wait for a human page read.

---

## Sibling skills

Same standard, separate repos (install only what you need):

| Skill | Repo |
|---|---|
| [IPO Breakdown](https://github.com/VitruvianBrain/ipo-breakdown) | `ipo-breakdown` |
| [SEBI Order Decoder](https://github.com/VitruvianBrain/sebi-order-decoder) | `sebi-order-decoder` |
| [Annual Report Red Flags](https://github.com/VitruvianBrain/annual-report-red-flags) | `annual-report-red-flags` |
| [Corporate Action Explainer](https://github.com/VitruvianBrain/corporate-action-explainer) | `corporate-action-explainer` |
| [MF Factsheet Reader](https://github.com/VitruvianBrain/mf-factsheet-reader) | `mf-factsheet-reader` |

---

## Disclaimer

See [DISCLAIMER.md](./DISCLAIMER.md). Education only. Not investment, tax or legal advice. Not research recommendations or investment advice under the SEBI (Research Analysts) or (Investment Advisers) Regulations. Author is not a SEBI-registered RA or IA. Personal project — not related to any employer.

## License

MIT — see [LICENSE](./LICENSE).
