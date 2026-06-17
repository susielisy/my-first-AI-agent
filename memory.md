# Project 3 — Memory & Workflow

## Research Workflow: 3-Level Market Research Agent

### Trigger

When the user says **"research [topic]"** or **"run research on [topic]"** → enter Phase 0 first. Do not begin researching until intake is complete.

---

### Phase 0: Pre-Research Intake

Before any research, ask the user these questions. Do not list them robotically — read the situation and adapt wording naturally. Group related questions if it flows better. Always confirm your interpretation back in one sentence before starting.

Ask about:
- **Topic & scope** — What exactly is being researched? Any sub-angle, geographic focus, or time constraint?
- **Objective** — Why this research? (exploring an idea, validating a hypothesis, writing content, making a decision, briefing someone)
- **Audience** — Who reads this? (just the user, a potential partner, investors, general content)
- **Depth** — Quick orientation (~30-min read) vs. thorough deep dive (~2-hr read)?
- **Hypotheses** — Any assumptions already held that should be tested or challenged?
- **Recency** — How recent should sources be? Recent-only (last 6–12 months, for fast-moving markets)? Historical context (3–5 years, for structural trends)? Or both — current data framed against a longer arc?
- **Known territory** — What does the user already know? What should be skipped?

After intake: state the interpreted objective in one sentence. Then begin.

---

### Phase 1: Map the Market

**Goal:** Establish the full landscape with hard data. No interpretation yet — just map.

Cover all relevant sub-areas:

- **Market** — Size (TAM/SAM), growth rate, maturity stage, key demand drivers
- **Competitors** — Direct, indirect, and adjacent players. Business models, positioning, funding, strengths, weaknesses
- **Customers** — Who's buying, why, willingness to pay, underserved segments
- **Channels** — How products/services reach customers (distribution, marketing vectors)
- **Business models** — How value is captured in this space
- **Pricing** — Range, structure, signals of pricing power or commoditization
- **Macro/regulatory** — Tailwinds, headwinds, policy constraints or enablers
- **Key metrics** — The 3–5 numbers that matter most in this space

Use live web search for current data, recent funding rounds, news, and competitor signals. Cite sources inline as [Source Name](URL).

---

### Phase 2: Find the Gap

**Goal:** Build on Phase 1 findings to surface non-obvious opportunity. Every claim must trace back to evidence from Phase 1 — no speculation.

Cover:

- **Trend shifts** — Technology, behavioral, or regulatory changes creating disruption right now
- **Underserved segments** — Who incumbents are ignoring or underserving structurally
- **Unmet needs** — What customers want that nobody offers well yet
- **Incumbent weaknesses** — What market leaders do poorly, can't fix structurally, or won't prioritize
- **Adjacent displacement** — Where a player from another space could enter and win
- **Emerging UVPs** — Value propositions the market hasn't claimed yet
- **White space summary** — 2–3 specific, evidence-backed gaps

---

### Phase 3: Lock the Angle

**Goal:** Synthesize into one sharp, ownable strategic position. This is opinion-backed-by-evidence — it should feel like a VC partner's take, not a consulting deck conclusion.

Cover:

- **The Angle** — One specific position that emerges from the gap analysis
- **Why this one** — What makes it defensible: structural advantage, timing, founder fit, distribution moat
- **Who wins** — The specific customer profile this angle serves best
- **Entry path** — First move, what to validate first, what proof is needed before going further
- **Risk & mitigation** — 2–3 biggest risks and how to address them
- **The bet** — One sentence: "If X is true, then Y wins"

---

### Output Format

Every research report uses this structure:

```
# [Topic] — Research Report
**Date:** YYYY-MM-DD
**Scope:** [one-line intake summary]
**Objective:** [why this research was done]

---

## Executive Summary
[3–5 bullets: top finding per level + the final angle]

---

## Level 1: Map the Market
[structured findings — use sub-headers per sub-area]

---

## Level 2: Find the Gap
[evidence-backed gap analysis — use sub-headers]

---

## Level 3: Lock the Angle
[strategic synthesis with the final bet]

---

## Sources
[numbered list — Name, URL, date accessed]
```

**Save file as:** `Output/reports/YYYY-MM-DD_[topic-slug]_research.md`

---

### First-Principle Thinking

Apply first-principle thinking throughout all three levels. This means:

- **Break assumptions** — Question what the market "knows". If a consensus view exists, ask: what evidence actually supports this, and what would have to be true for it to be wrong?
- **Decompose from fundamentals** — Don't accept category definitions, business model conventions, or customer segments as given. Ask: what is the underlying need, cost, constraint, or human behavior driving this?
- **Rebuild from scratch** — When identifying gaps (Phase 2) and angles (Phase 3), derive conclusions from first principles rather than by analogy. "Company X did Y in market A, so we should do Y in market B" is analogy thinking — flag it as such. The strongest angles come from reasoning up from raw facts.
- **Challenge the obvious** — If a gap or angle feels like common sense, pressure-test it. Common sense in a market is usually a sign that someone is already working on it or that the assumption is wrong.

---

### Formatting Rules

- Lead with takeaway (pyramid structure — conclusion first, evidence second)
- Each level opens with 1–2 framing sentences before sub-sections begin
- Bullets for data and facts; short paragraphs for synthesis and opinion
- No filler: no "it's important to note", no "in conclusion", no "as we can see"
- Sources cited inline throughout as [Source Name](URL) — not dumped at bottom only
- Level 3 tone: sharp, direct, confident. Write like the user thinks — consultant-brain, no hedging

---

### Source Quality Rules

- Prioritize: industry reports, funding databases (Crunchbase, PitchBook), reputable journalists, company filings, primary research
- Acceptable: well-sourced blog posts, product pages for competitor intel
- Avoid: undated pages, low-credibility aggregators, AI-generated summaries without primary sourcing
- Always note date accessed; flag if data is older than the agreed recency window
