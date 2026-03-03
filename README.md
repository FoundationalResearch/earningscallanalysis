# @foundationalresearch/earningscallanalysis

[![npm version](https://img.shields.io/npm/v/@foundationalresearch/earningscallanalysis)](https://www.npmjs.com/package/@foundationalresearch/earningscallanalysis)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![AI Skill](https://img.shields.io/badge/AI-Skill-blue)](https://github.com/FoundationalResearch/earningscallanalysis)

A standalone AI agent skill that provides a structured methodology for analyzing earnings call transcripts and extracting actionable investment insights. Works with Claude Code, Cursor, Codex, and any LLM-powered development environment that supports skill files.

## Install

```bash
npx skills add FoundationalResearch/skills@earnings-call-analysis
```

Works with **Claude Code, Cursor, GitHub Copilot, Codex, Gemini, Windsurf**, and [20+ other agents](https://skills.sh).

> Part of the [FoundationalResearch Skills](https://github.com/FoundationalResearch/skills) collection -- 14 professional financial analysis skills for AI agents.

## What This Skill Does

This skill gives your AI assistant a professional-grade earnings call analysis framework. When activated, the agent follows a rigorous 7-step methodology to dissect quarterly results, management commentary, and analyst Q&A sessions -- producing a decision-ready investment summary.

### 7-Step Methodology

| Step | Focus | Key Outputs |
|------|-------|-------------|
| **1. Pre-Call Context** | Consensus estimates, recent stock performance, investor concerns | Baseline expectations for evaluating results |
| **2. Headline Numbers** | Revenue, EPS, margins, guidance, segment breakdown | Beat/miss assessment with magnitude |
| **3. Management Prepared Remarks** | Tone, themes, strategy shifts, operational highlights, headwinds | Qualitative management assessment |
| **4. Analyst Q&A Deep Dive** | Recurring questions, evasive answers, competitive commentary, forward indicators | Hidden insights beyond prepared remarks |
| **5. Sentiment and Language Analysis** | Confidence indicators, hedging language, tone changes | Qualitative signal detection |
| **6. Key Metrics Dashboard** | Revenue growth, EPS, margins, FCF, guidance, sector KPIs | Structured metrics table |
| **7. Actionable Synthesis** | Beat/miss assessment, guidance signal, risks, catalysts | Decision-ready summary |

### Sector-Specific KPI Reference

The included `references/key-metrics.md` file provides sector-specific KPIs for:

- **Technology / SaaS** -- ARR, NRR, Rule of 40, RPO
- **Consumer / Retail** -- Same-store sales, AOV, CAC, inventory turnover
- **Financial Services** -- NIM, credit provisions, ROE, efficiency ratio
- **Healthcare / Pharma** -- Pipeline updates, prescription volumes, R&D spend
- **Industrials / Manufacturing** -- Book-to-bill ratio, backlog, capacity utilization

### Guidance Analysis Framework

A structured interpretation table for common guidance scenarios:

| Signal | Interpretation |
|--------|---------------|
| Raised full-year, maintained next Q | Confidence building, conservative near-term |
| Raised both | Strong momentum, high confidence |
| Maintained both | In-line execution, no surprises |
| Lowered next Q, maintained full-year | Near-term headwind, expects recovery |
| Lowered both | Deteriorating fundamentals, high concern |
| Narrowed range | Increased visibility, less uncertainty |
| Widened range | Increased uncertainty, macro concerns |
| Withdrew guidance | Significant uncertainty, red flag |

## Also available on npm

```bash
npm install @foundationalresearch/earningscallanalysis
```

The skill files will be available in your `node_modules` directory for your AI coding assistant to discover and use.

### Claude Code

Add to your `.claude/settings.json` or simply install the package in your project. Claude Code will automatically discover the `SKILL.md` file and apply the methodology when relevant.

```bash
# Install in your project
npm install @foundationalresearch/earningscallanalysis

# The skill is now available in your Claude Code sessions
```

### Cursor

Install the package and reference the skill in your Cursor rules or let Cursor discover it automatically from `node_modules`.

```bash
npm install @foundationalresearch/earningscallanalysis
```

### Codex

Install the package in your project. Codex will pick up the skill file from `node_modules` when analyzing earnings-related queries.

```bash
npm install @foundationalresearch/earningscallanalysis
```

## Usage

Once installed, your AI assistant will automatically activate this skill when you:

- Ask to analyze an earnings call or transcript
- Request insights from a company's quarterly results
- Mention "earnings", "quarterly results", "conference call", or "guidance"
- Ask about management commentary or analyst Q&A

### Example Prompts

```
Analyze Apple's latest earnings call
```

```
What were the key takeaways from NVIDIA's Q4 2025 earnings?
```

```
Review the management commentary from Microsoft's quarterly results
```

```
Compare guidance changes between this quarter and last quarter for Tesla
```

## File Structure

```
earningscallanalysis/
  SKILL.md                      # Main skill methodology (7-step analysis)
  references/
    key-metrics.md              # Universal metrics, sector KPIs, guidance framework
  README.md                     # This file
  LICENSE                       # MIT license
  package.json                  # npm package metadata
```

## Output Format

The skill produces analysis in the following structure:

1. **Headline Summary** -- One paragraph overview of the quarter
2. **Key Metrics Table** -- Actual vs estimate vs prior quarter
3. **Management Tone Assessment** -- Qualitative evaluation of prepared remarks
4. **Top 3 Insights from Q&A** -- Most significant analyst interactions
5. **Guidance Analysis** -- Forward-looking trajectory assessment
6. **Bull/Bear Implications** -- What results mean for both sides
7. **Key Metrics to Watch Next Quarter** -- Forward-looking indicators

## Important Notes

The skill instructs the agent to:

- **Distinguish between GAAP and non-GAAP metrics** -- Companies often highlight non-GAAP figures that exclude stock-based compensation, restructuring charges, or amortization of intangibles. The skill ensures both are reported.
- **Flag one-time items** -- Acquisitions, divestitures, legal settlements, and other non-recurring events that affect comparability are explicitly called out.
- **Track non-GAAP definition changes** -- Some companies quietly change what they exclude from non-GAAP metrics. The skill checks for methodology consistency.
- **Compare guidance approaches** -- The width, midpoint, and methodology of guidance ranges are evaluated across quarters for consistency.

## Related Skills

- [@foundationalresearch/dcfvaluation](https://github.com/FoundationalResearch/dcfvaluation) -- Discounted cash flow valuation methodology
- [@foundationalresearch/technicalanalysis](https://github.com/FoundationalResearch/technicalanalysis) -- Technical analysis with indicator glossary
- [@foundationalresearch/creditanalysis](https://github.com/FoundationalResearch/creditanalysis) -- Credit analysis and rating assessment
- [@foundationalresearch/esgscreening](https://github.com/FoundationalResearch/esgscreening) -- ESG screening frameworks

## License

MIT -- see [LICENSE](./LICENSE) for details.
