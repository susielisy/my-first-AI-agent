# My First AI Agent — 3-Level Market Research Agent

I built a 3-level research agent using Claude Code. It produces structured, evidence-backed market research using a three-phase framework: map the market, find the gap, lock the angle.

Disclaimer: This is a practice project I did following Teacher's Tech YT video. A lot of the content used below is directly from his video, with my own twist referncing other resources. I recommend following his video doing this too - very beginner friendly.

---

## What This Agent Does

Give it a topic and it runs a rigorous research workflow:

- **Phase 1 — Map the Market:** Hard data on market size, competitors, customers, channels, pricing, and macro trends
- **Phase 2 — Find the Gap:** Non-obvious opportunities traced back to Phase 1 evidence — underserved segments, incumbent weaknesses, white space
- **Phase 3 — Lock the Angle:** One sharp, defensible strategic position with entry path, risk analysis, and a single-sentence bet

Output is a structured markdown report saved to `Output/reports/`.

---

## Setup

### 1. Install Claude Code

Follow the setup guide at [claude.ai/code](https://claude.ai/code).

### 2. Create your `CLAUDE.md`

This file tells Claude who you are and how to work with you. Create it in your project root. Include:

- **Project context** — What you're building this agent for (research, content, decision-making, etc.)
- **About you** — Your background and domain knowledge so Claude can calibrate depth and tone
- **Rules** — Your working preferences (e.g., ask clarifying questions before starting, show plan before executing)
- **Project structure** — Where to save files, which folders to read from

Example structure:
```
# Project Context
[What this agent helps you do]

# About Me
[Your background — helps Claude calibrate depth and tone]

# Rules
- Always ask clarifying questions before starting a complex task
- Show your plan and steps before executing
- Save all output files to Output/reports/
- Cite sources when doing research

# Project Structure
- Save workflow and memory in memory.md
- Save all research reports to Output/reports/YYYY-MM-DD_[topic]_research.md
```

### 3. Copy the Research Workflow

Copy [`memory.md`](memory.md) into your project. This is the full agent prompt — it defines the pre-research intake, all three research phases, output format, first-principles thinking rules, and source quality standards.

Start a Claude Code session and say:
```
research [your topic]
```

---

## How to Use

The agent is trigger-based. Say `research [topic]` or `run research on [topic]` to start.

It will first ask intake questions to scope the research before doing anything — objective, audience, depth, recency, hypotheses, and what you already know. Then it runs the three phases and saves a structured report.

---

## What's in This Repo

| File | Purpose |
|------|---------|
| `memory.md` | The full research agent workflow — copy this into your project |
| `README.md` | This file |

> **Not included:** `CLAUDE.md` (personal — create your own using the structure above), `Output/` (research reports generated during use)
