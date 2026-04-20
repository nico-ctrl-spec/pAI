---
name: peec-ai-icp-scorer
description: Use this skill whenever you need to evaluate whether a company is a good fit for Peec AI, score a prospect against the ICP, identify the right contacts to reach out to, or prioritise a list of target accounts. Triggers on requests like "is [company] a good fit for Peec?", "score this prospect", "who should I contact at [company]", "build me a target list", "prioritise these accounts", or any prospecting and account qualification work for Peec AI sales.
---

# Peec AI — ICP Scoring & Prospecting Skill

Use this skill to evaluate and score any company as a Peec AI prospect, identify the right contacts, and output a prioritised recommendation.

## Step 1 — Gather inputs

Before scoring, confirm you have (or can research):
- Company name and website
- Industry / product category
- Employee count (approximate)
- Funding stage and amount
- HQ location / markets served
- Whether they have a content or SEO team (LinkedIn or blog signals)
- Any recent trigger events (new CMO, funding, product launch, rebranding)

If inputs are incomplete, ask the user or search the web before scoring.

---

## Step 2 — Score against ICP dimensions

Score each signal below. Maximum 20 points.

### Positive signals (add points)

| Signal | Points | How to detect |
|---|---|---|
| Active SEO investment (Semrush/Ahrefs user, active blog, SEO job postings) | +5 | LinkedIn jobs, SimilarWeb, blog quality |
| Competitor visible in AI search answers (can test manually) | +5 | Ask ChatGPT "best [category] tool" |
| Organic traffic decline YoY | +5 | SimilarWeb, Semrush traffic estimates |
| Competitive category (3+ funded rivals) | +5 | Crunchbase, G2 category |
| Recent leadership change (CMO, VP Marketing, CEO) | +4 | LinkedIn, press releases |
| Series B/C funding stage | +4 | Crunchbase, PitchBook |
| Content team exists in-house (content manager, SEO lead roles on LinkedIn) | +3 | LinkedIn people search |
| AI-native product or positioning | +3 | Website, press, job descriptions |

**Maximum: 34 points (cap at 20 for normalisation)**

### Hard disqualifiers (output "Poor fit" if any apply)

- No content or SEO function (nothing to act on Peec's recommendations)
- Pure offline / local business
- Pre-revenue or very early stage (<$500K ARR)
- Requires SOC 2 Type II compliance for tool procurement
- Explicitly expects content generation, not just monitoring
- Fortune 500 with central IT procurement (Profound is better placed)

---

## Step 3 — Identify deal type

**Direct brand** (company tracks their own AI presence):
→ Entry plan: Pro (€205) or Advanced (€425)
→ Champion: Head of SEO, VP Marketing, Growth Lead
→ Economic buyer: CMO, VP Marketing, CEO (for small companies)

**Agency** (manages clients' AI visibility):
→ Entry plan: Essential (€205) — 3 projects, 3 pitch projects
→ Champion: Head of SEO, Strategy Director, Agency Founder
→ Economic buyer: Same (agencies often have fast decisions)

---

## Step 4 — Identify contacts

For each account, identify 2–3 contacts across the buying committee:

| Role type | Who to find | How to find them |
|---|---|---|
| **Champion** | Head of SEO, SEO Manager, Growth Marketing Lead, Content Director | LinkedIn people search at company |
| **Economic buyer** | CMO, VP Marketing, CEO (for <200 employee companies) | LinkedIn, Crunchbase team page |
| **Influencer** | VP Sales (if framing as pipeline tool), CRO, Chief of Staff | LinkedIn |

For agencies:
| Role type | Who |
|---|---|
| Champion + buyer | Agency Founder, Head of SEO, Strategy Director |
| Influencer | Head of Client Services, Managing Director |

---

## Step 5 — Output format

Always output a structured scorecard:

```
PROSPECT SCORECARD — [Company Name]

DEAL TYPE: Direct brand / Agency

ICP SCORE: X/20
Qualification: Top priority (18-20) / Nurture (12-17) / Deprioritise (<12)

SIGNALS DETECTED:
✓ [Signal] — [brief evidence]
✗ [Disqualifier if any]

RECOMMENDED ENTRY PLAN: [Plan name + price]

CONTACTS:
1. [Name or title to search] — [Title] — [Role: Champion/Buyer/Influencer]
   Why: [One sentence rationale]

2. [Name or title to search] — [Title] — [Role]
   Why: [One sentence rationale]

3. [Optional third contact]

URGENCY SIGNAL:
[One specific, recent event that makes NOW the right time to reach out]

RECOMMENDED OUTREACH HOOK:
[One sentence that should open the cold email or LinkedIn DM — specific to this company]

RISKS / CAVEATS:
[Any reasons this deal might stall — no content team, SOC 2 concern, etc.]
```

---

## Reference: Key facts to include in outreach

**Peec AI talking points (always accurate):**
- Setup under 10 minutes, results same day
- Tracks ChatGPT, Gemini, Perplexity, Google AI Overviews, Microsoft Copilot
- Gap Analysis shows exactly where competitors are cited but you're not
- Actions page = prioritised GEO to-do list with Opportunity Scores
- Looker Studio connector = embed AI visibility in existing client dashboards
- Agency Pitch Projects = free 7-day GEO audit for prospects
- €29M raised, 2,000+ customers, adding ~300/month
- UI scraping (not APIs) = authentic real-user simulation

**Competitors to reference in outreach:**
- **Profound** (enterprise, $499/mo+, 3-month procurement) — use when prospect is mid-market and speed matters
- **Semrush** (incumbent, tracks Google not AI) — use when prospect already uses Semrush
- **Otterly.AI** (budget, limited) — don't mention; Peec is in a different tier

**Pricing anchors:**
- Pro plan €205/mo = less than a one-day consultant rate
- Agency Essential €205/mo = resellable to clients at €500–€1,500/mo (3–7x margin)
- Advanced €425/mo = expense-able by a VP Marketing without procurement

---

## Notes on high-score vs. low-score signals

**Highest predictive signals for fast close:**
1. Head of SEO who already tracks Google rankings (mental model transfer is instant)
2. New CMO/VP Marketing in last 6 months (wants to own a new channel)
3. Company has published content about AI search (already thinking about this)
4. Recent brand repositioning (worried their new narrative isn't reaching AI buyers)
5. Post-merger rebranding (AI models may still reference legacy brand)

**Common false positives (looks like ICP but usually isn't):**
- Large enterprise with big content team but centralised procurement → Profound territory
- Startup with content plans but no content team yet → churn risk
- Brand that uses AI tools internally but has no buyers who research via AI → low urgency
