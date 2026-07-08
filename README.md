# itr-filing-india

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that guides a person, step by step, through filing their own Income Tax Return (ITR) in India on the [incometax.gov.in](https://www.incometax.gov.in) e-filing portal.

Built for **AY 2026-27 (FY 2025-26)**.

> [!WARNING]
> **This is educational guidance, not tax advice, and it is tied to a specific assessment year.** Tax slabs, deduction limits, rebate thresholds, and filing deadlines change every year — sometimes mid-season. Always re-verify the current figures on incometax.gov.in before relying on anything here. For complex situations (business books, foreign assets, large capital gains, NRI residency, a tax notice already received), consult a qualified Chartered Accountant. The author accepts no liability for filings made using this skill.
>
> **Verify the AI's output — it can make mistakes.** This skill is run by an AI assistant, which can compute tax incorrectly, apply the wrong slab, or pick the wrong ITR form. Always cross-check its calculations, form selection, and figures against Form 26AS, the AIS, and the portal's own tax computation before submitting. Treat its guidance as a starting point to verify, not a final answer to trust blindly.

## What it does

The skill turns Claude into a knowledgeable filing guide. It helps a person:

- Pick the correct ITR form (ITR-1 / 2 / 3 / 4) and avoid a defective-return notice under Section 139(9)
- Choose between the **old and new tax regimes** by actually computing tax both ways
- Work out deductions (80C, 80D, 24(b) home-loan interest, HRA, the full Chapter VI-A list) with the right per-regime rules
- Assemble and reconcile documents (Form 16, Form 26AS, AIS/TIS, etc.)
- Walk through the portal screens, pay any balance tax, and **e-verify** (the step people forget)

It does **not** log in, see pre-filled data, or submit anything — the person does that on the portal.

## Structure

```
itr-filing-india/
├── SKILL.md                        # Workflow + how-to-communicate guidance
└── references/
    ├── form-selection.md           # ITR-1/2/3/4 eligibility, exclusions, decision tree
    ├── tax-regimes.md              # Slabs (all ages), surcharge, 87A rebate, cess, regime logic
    ├── deductions.md               # Standard deduction, HRA, 24(b), full Chapter VI-A, per regime
    ├── documents.md                # The forms + a checklist by income type
    └── filing-process.md           # Portal steps, reconciliation, e-verify, deadlines, late fees
```

The skill uses progressive disclosure: `SKILL.md` holds the workflow and points to the reference files, which are read only when a given step needs them.

## Installation

**Claude.ai / Claude Desktop:** Package the skill and upload it, or use the `.skill` file if provided.

**Claude Code:** Place the `itr-filing-india/` folder in your skills directory (e.g. `~/.claude/skills/`).

The skill triggers automatically when someone asks for help with an Indian ITR — filing, form selection, regime choice, deductions, or deadlines.

## Scope & limitations

- **India only**, individual income tax. Not for GST, TDS returns filed by deductors, or corporate tax.
- **AY 2026-27 figures.** See the warning above.
- Figures were verified against the Income Tax Department portal and reputable current sources at the time of writing.

## Contributing

Because this skill is year-bound, the most valuable contributions are annual updates to slabs, limits, and deadlines when a new Finance Act lands. Please cite the official source (incometax.gov.in or the Finance Act) in any PR that changes a figure.

## License

[MIT](LICENSE)
