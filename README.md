# Serenity Skill

> **Find the bottleneck before the market names it.**

**Serenity Skill** is an OpenClaw / GSD skill for researching AI and semiconductor supply-chain opportunities through a Serenity-inspired lens: hidden bottlenecks, functional monopolies, second-order beneficiaries, evidence chains, and thesis drift.

It is built for people who want to understand *how* a great supply-chain thesis is formed — not blindly copy tickers from social media.

<p align="center">
  <strong>Unknown bottlenecks → evidence chains → scored research watchlists</strong>
</p>

---

## Why this exists

Most AI investing content stops at the obvious names:

- GPUs
- hyperscalers
- data centers
- headline semiconductor winners

But the most interesting research often lives one or two layers deeper:

- Who makes the substrate?
- Who inspects the yield-critical component?
- Who owns the feedstock that constrains the substrate?
- Which old-economy company suddenly becomes strategic because architecture changed?
- Which “boring” supplier becomes impossible to ignore once capex flows through the stack?

This skill turns that style of research into a repeatable workflow.

---

## What it does

Serenity Skill helps an agent:

1. **Extract Serenity-style insights** from X.com / web research.
2. **Map hidden AI and semiconductor bottlenecks** across photonics, CPO, HBM, test, packaging, power, substrates, inspection, and data-center infrastructure.
3. **Separate social signal from evidence** using filings, earnings calls, product pages, grants, customer qualification, and credible market data.
4. **Score candidate theses** with a structured research rubric.
5. **Build public-friendly watchlists** that separate high-priority research candidates from case studies and hype-driven setups.

---

## The core idea

The target is not simply a “cheap semiconductor stock.”

The target is a company that sits on a constraint the market has not fully connected to the AI buildout:

```text
Mega-cap AI demand
        ↓
Architecture shift
        ↓
Supply-chain constraint
        ↓
Underfollowed supplier
        ↓
Evidence-backed thesis
```

The skill asks five questions for every candidate:

| Question | What it checks |
|---|---|
| **Real bottleneck** | What exact constraint does this company own? |
| **Second-order link** | How does AI capex flow into this supplier? |
| **Evidence chain** | What confirms the thesis beyond social posts? |
| **Valuation mismatch** | Why might the market still be missing it? |
| **Catalyst** | What could force discovery or re-rating? |

---

## Methodology lenses

Serenity Skill includes several research lenses inspired by Serenity-style supply-chain thinking:

### Functional monopoly

Look for narrow control points where one company or a tiny oligopoly may control a mission-critical function.

Examples of the *type* of node:

- CPO inspection
- InP substrates
- glass core substrates
- SOI substrates
- HBM compression
- MBE / MOCVD tooling

### Bottleneck within a bottleneck

Once you find a bottleneck, go one layer upstream.

```text
Optical interconnects
        ↓
Lasers
        ↓
InP substrates
        ↓
Laser-grade feedstock / refining
```

The best research often appears after asking: **what bottlenecks the bottleneck?**

### Architecture-cycle sequencing

A theme like photonics is not one trade. It can move through phases:

```text
Early leaders → transitional bridge names → CPO / ELS pure plays → next-gen packaging variants
```

The skill asks which phase is currently priced — and which phase may be next.

### Thesis drift

A great thesis can become invalid.

The skill forces each candidate to include:

- key risks
- what would disprove the thesis
- whether a recent social-media re-rating already pulled returns forward

---

## Example prompts

Try prompts like:

```text
Use serenity-skill to research hidden bottlenecks in the CPO supply chain.
```

```text
Build a Serenity-style watchlist for HBM test and advanced packaging suppliers.
```

```text
Map the bottleneck-within-bottleneck chain for silicon photonics and score the best research candidates.
```

```text
Update my watchlist and flag which names are now post-rerating caution cases.
```

```text
Prioritize these candidates using the Serenity methodology: PLAB, AEHR, FORM, ONTO, COHR, AAOI.
```

---

## Example output

The skill produces research outputs like:

```markdown
## Serenity-style supplier research

### Ranked watchlist
| Rank | Ticker | Role | Score | Status | Why it matters | Main risk |
|---:|---|---|---:|---|---|---|
| 1 | EXAMPLE | CPO inspection | 8.4 | High-priority research candidate | Possible yield-critical control point | Evidence still needs primary-source confirmation |

### Theme map
- Core bottleneck layer: inspection / substrates / tooling
- Bottleneck-within-bottleneck layer: yield, qualification, feedstock, policy
- Second-order beneficiaries: upstream equipment and specialty materials

### Evidence notes
- Confirmed: company filing / earnings call / product page
- Inferred: supply-chain mapping
- Speculative: future customer qualification
```

---

## Install

Clone or copy this repository into your OpenClaw / agents skills directory as `serenity-skill`.

```bash
git clone <your-repo-url> ~/.agents/skills/serenity-skill
```

Then confirm it is visible:

```bash
openclaw skills check | grep serenity-skill
```

If you keep the repo somewhere else, you can symlink it:

```bash
ln -s /path/to/serenity-skill ~/.agents/skills/serenity-skill
```

---

## Repository structure

```text
serenity-skill/
├── SKILL.md
├── workflows/
│   ├── discover-and-score-suppliers.md
│   ├── research-shortlist.md
│   └── update-watchlist.md
├── references/
│   ├── serenity-methodology.md
│   ├── evidence-standards.md
│   └── research-risk-and-sizing.md
└── templates/
    ├── candidate-scorecard.md
    └── watchlist-output.md
```

### How the skill loads context

`SKILL.md` is the router. It selects the right workflow.

Each workflow includes a required reading list, so the agent reads the relevant methodology, evidence standards, risk framework, and output template before producing research.

---

## What this is not

This is **not**:

- financial advice
- a buy/sell signal generator
- a copy-trading system
- an endorsement of any public investor
- a substitute for reading filings and doing your own work

This is a research workflow for building better questions.

---

## Disclaimer

This project is independent and unaffiliated with Serenity / `@aleabitoreddit`, X.com, or any company mentioned in generated research.

All outputs are for educational and research purposes only. Always verify claims with primary sources before making financial decisions.

---

## One-line philosophy

> Don’t chase the ticker. Map the constraint.
