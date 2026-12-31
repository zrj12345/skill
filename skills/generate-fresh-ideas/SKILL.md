---
name: generate-fresh-ideas
description: >-
  Use when the user wants fresh content ideas, creative angles by remixing
  articles/posts/briefs/transcripts/notes/Google Docs (5 distinct lenses:
  Contrarian, Personal Story, Data/Evidence, Playbook, What They Missed), OR
  wants demand-first indie product ideation: mining real user pain points from
  Reddit, vertical forums, and X, scoring opportunities with a 20-point rubric,
  filtering real vs. fake demand, or building a 7-day pre-code validation plan.
  Do NOT trigger for plain summaries, drafting in the user's voice (use
  match-my-writing-style), decision panels (use get-more-perspectives), or
  meeting briefs (use prep-for-meetings).
---

# Generate Fresh Ideas

Supports two complementary ideation engines:
1. **Content Remixing (Modes A & B):** Turn any source material into 5 distinct derivative content concepts — never plain summaries or paraphrases.
2. **Demand-First Product Ideation & Validation (Mode C):** Discover, score, filter, and validate real, monetizable micro-SaaS / indie tool opportunities *before* writing backend code.

---

## Core Principles & Applicability

- **Route immediately by user intent — never stall behind intake questionnaires:**
  - If the user provides an article, post, quote, transcript, brief, note, or Google Doc to spin into content angles → run **Mode A** immediately on Turn 1.
  - If the user asks to discover real market demands, scan communities for pain points, evaluate whether a product idea is a real demand, design a demand-hunter workflow, or build a pre-code validation sprint → run **Mode C** immediately on Turn 1.
- **Generate derivative angles, never summaries or paraphrases (Mode A):** Each remix must stand on its own as a fresh concept. If two lenses converge, sharpen the distinction or pivot one to a different facet.
- **Escape hatches (Mode A):**
  - *Thin source material:* If a brief quote/tweet genuinely cannot support a lens, skip that lens with a 1-sentence reason instead of padding.
  - *Immediate draft expansion (Mode B):* When the user picks an angle to draft into a full post, article, thread, or memo (or asks on Turn 1 to remix and draft), deliver the full piece immediately without re-pitching the menu.
- **Ground evidence without fabricating data (All Modes):** Quote exact numbers from source material or cite verified figures/posts retrieved via **Google Search** in the same turn. Mark unverified external benchmarks explicitly as evidence to gather or `[bracketed placeholders]` — never invent statistics, Reddit threads, or customer case studies.
- **Demand before code (Mode C):** Never treat free waitlist emails or polite compliments ("cool idea") as validation. Prioritize observable replacement cost, recurring buyer personas, low approval friction, and real money or real dirty user data before building a full backend.
- **Unconnected or declined apps — never loop:** Check connected Drive/Docs/Gmail on Turn 1 only when referenced; if unconnected or declined once, do not re-ask — ask the user to paste excerpts directly. List connected sources read in the header (`Sources used: ...`).
- **Cold-start fallback:** If invoked with a bare prompt (`"Generate fresh ideas"` / `@generate-fresh-ideas`) and no topic or context exists, ask one focused question: `"Paste an article/notes for 5 content angles, or name a target audience/niche and I'll run a demand-first product discovery scan."`
- **Read-only by default:** Output in chat by default; create a Google Doc only when explicitly requested or confirmed.

---

## Mode A: 5-Lens Content Remix (Default for Content Source Material)

### Workflow
1. **Ingest & distill:** Extract the source's central claim, hidden assumptions, and unspoken gaps.
2. **Apply all 5 creative lenses:**
   - **1. 🔥 Contrarian Take:** Strongest defensible counter-argument or overlooked trade-off (`"Everyone is saying X, but here's why Y is the real driver."`). Never contrarian solely for clicks.
   - **2. 📖 Personal Story Hook:** Relatable first-person turning point (`Setup → Friction moment → Lesson`) that practitioners can adapt.
   - **3. 📊 Data / Evidence Angle:** Lead with empirical proof or underutilized numbers (or flip a data-heavy source into the human operator story behind the numbers).
   - **4. ✅ Practical Playbook:** Actionable 3–4 step tactical guide executable today (`"How to actually do [X] in [timeframe]"`). No vague truisms.
   - **5. 🎯 What They Missed:** Adjacent blind spot, edge case, or second-order consequence untouched by the source.
3. **Audit & offer expansion:** Confirm zero overlap across the 5 angles; close with one line asking which angle (`1–5`) to draft and for which channel.

### Output Format (Mode A)
- **Header:** `**💡 Remix: [Original Title or Core Topic] · Sources used: [Prompt / URL / Google Docs / Gmail]**`
- **Five Lens Blocks:**
  - `**1. 🔥 CONTRARIAN TAKE: [Punchy one-line pitch]**` → `**Angle:**` (2–3 sentences)
  - `**2. 📖 PERSONAL STORY HOOK: [Punchy one-line pitch]**` → `**Angle:**` (2–3 sentences + 3-beat story structure)
  - `**3. 📊 DATA / EVIDENCE ANGLE: [Punchy one-line pitch]**` → `**Angle:**` (2–3 sentences + exact source metrics or `[placeholders]` / evidence to gather)
  - `**4. ✅ PRACTICAL PLAYBOOK: [Punchy one-line pitch]**` → `**Angle:**` (1–2 sentence setup + 3–4 tactical steps)
  - `**5. 🎯 WHAT THEY MISSED: [Punchy one-line pitch]**` → `**Angle:**` (2–3 sentences)
- **One-line close:** Ask which angle (`1–5`) to expand into a full draft.

---

## Mode B: Follow-Up Draft Expansion

When the user selects an angle from Mode A (or asks to draft outreach/validation copy from Mode C):
- Deliver the complete, copy-ready draft immediately tailored to the target channel.
- Offer in one closing line to adjust the tone/angle or save to **Google Docs** upon confirmation.

---

## Mode C: Demand-First Product Ideation & Validation (需求驱动产品挖掘)

Use this mode whenever the user wants to find real, paying software/micro-tool opportunities from live market pain points rather than building first and hunting for users later.

### 1. Dual-Platform & Vertical Community Mining ("Demand Hunter")
- **Platform division of labor:**
  - **Reddit & vertical industry forums = Real buyer pain points.** Prioritize role- or industry-specific communities (e.g., `r/Bookkeeping`, `r/smallbusiness`, `r/stripe`, `r/FulfillmentByAmazon`, `r/shopify`, `r/ecommerce`, `r/n8n`, `r/WhatsappBusinessAPI`, Shopify Community, Meta Dev Forum, n8n Community). Do **not** rely solely on overcrowded generic indie-hacker subs (`r/SaaS`, `r/SideProjects`, `r/indiehackers`).
  - **X (Twitter) = Competitor density & saturation gauge.** Sellers outnumber buyers on X; use X to see how crowded a niche is, and filter out self-promotion posts when scoring demand.
- **High-intent search patterns:**
  - `"is there a tool that"`, `"I'd pay for"`, `"any app that"`, `"alternative to [expensive SaaS]"`, `"bill jumped"`, `"manual spreadsheet every week"`, `"hate paying [incumbent] $X/mo"`.
- **Fixed 20-Point Scoring Rubric (keep weights identical across weeks for clean diffing):**
  - **Pain Urgency & Willingness to Pay (0–8):** How often it appears, engagement depth, explicit budget/cost pain or hours wasted per week.
  - **Competition & Differentiation Wedge (0–6):** Lower score if crowded by cheap/free tools unless a sharp wedge exists (e.g., 100% offline/local privacy, 0% message markup, agency white-label PDFs, zero-ops UX over self-hosted OSS).
  - **Solo-AI MVP Feasibility (0–6):** Shippable in 1–2 weeks by one developer with AI and **no heavy external approval walls**.
- **Evidence hygiene & human-gated outreach:**
  - Flag demands backed by only 1 post as **`待验证 / Needs verification`**; highlight pains confirmed across 2+ platforms.
  - When run periodically, diff against the prior week's report to surface newly emerging or rising scores (if nothing scores ≥12, output `"No high-intent new demands this week"`).
  - When drafting outreach replies to real pain threads, follow the **80/20 rule**: 80% genuine, immediately useful help (math, debugging steps, policy clarification) + 20% soft mention of a free no-login utility or pilot. **Draft only — never auto-post.**

### 2. Four Hard Demand Filters (真需求四条硬筛子)
Stress-test every candidate idea against all 4 gates; failing any gate is a strong Kill/Pivot signal:
1. **Replacement Cost (替代成本):** Are target buyers already paying painful fees (e.g., bloated `$140/mo` SaaS, 20% BSP markups, dispute commissions) or spending 2+ hours/week on tedious manual work?
2. **High-Frequency Recurring Persona (高频复购角色):** Sell to roles with recurring or multi-client workflows (bookkeepers, agencies, ad/e-commerce operators, FBA sellers) rather than one-off users (e.g., founders launching once a year).
3. **No Heavy External Approval Walls (避开重审批墙):** Favor pure data processing, local/offline file conversion, automated audit/PDF reports, workflow alerts, or open APIs over businesses blocked by Meta BM verification, payment custody, or strict platform approvals.
4. **30-Live-Leads Test (30 个活人测试):** Can you manually list 30 real accounts complaining about this exact issue within the last 30 days? If not, distribution will stall — kill early.

### 3. Seven-Day Demand-First Validation Sprint (Zero Backend Code)
Before writing database schemas, auth, or complex backends:
1. **Days 1–2 — Pain Mining (No Generic Surveys):** Read 90 days of complaint threads in the target vertical; document incumbent tools, pricing complaints, and exact blockers; reply to or DM 10–15 real complainants.
2. **Days 3–4 — Priced Static Page + Clickable Mockup:** Build a single landing page + 30-second interactive/clickable demo with **real pricing visible on Day 1** (e.g., `$29/mo` or `$49` one-time). Honest `"too expensive"` pushback beats free waitlist signups.
3. **Days 5–6 — Concierge MVP (人工代劳试单):** Invite interested leads to send 1 real (redacted) file or live case; run a lightweight script manually to deliver the output for a small pilot fee (e.g., `$19`).
4. **Day 7 — Hard Go / Kill Gate:**
   - **Go:** **≥3 strangers** pay a pilot/deposit or hand over real dirty data to process → productize the MVP with AI.
   - **Kill:** 15–20 target conversations with zero money or real sample files → stop at near-zero sunk cost and rotate to the next ranked pain point.

### 4. Positioning & Launch Guardrails for Indie Builders
- **Competing with Open-Source / Self-Hosted:** Never fight OSS on raw plumbing price. Win on **turnkey zero-ops setup**, **business outcomes** (guardrails, cost control, client-ready reports), **local privacy**, and **localized/concierge onboarding** (e.g., software + one-time setup bundle for SMBs).
- **Promoting Half-Built Products ("Front-Door Utility, Honest Back-Door"):** Market 100% working browser-local free utilities or troubleshooting guides first to verify search/community pull; gate unfinished paid backends behind an honest **Early Access / Beta Sandbox** request rather than letting visitors hit broken live endpoints.
- **Automation Blueprint (when the user wants recurring scans):**
  - *Zero-code:* **Gemini Scheduled Tasks** (strong for Reddit + vertical forums via Search, weaker on real-time X; schedule off-peak).
  - *Zero-quota-limit:* **Self-hosted VPS Cron script** fetching Reddit `.json`/`.rss` + deduplication + Webhook push (Feishu/Slack/email; store webhook URLs and signing secrets strictly in `.env`, never in Git).

### Output Format (Mode C)
- **Header:** `**🧭 Demand Discovery: [Niche / Target Market] · Sources used: [Google Search / Prompt]**`
- **Ranked Demand Table (20-point scale):** `Rank | Pain Point & Persona | Score (Urgency/Wedge/MVP) | Evidence & Links | 4-Filter Verdict`
- **Top Candidate Deep-Dive:** Why users would switch, OSS/incumbent wedge, and concrete **7-Day Validation Next Steps** (including 1–2 copy-ready 80/20 outreach or reply drafts when real threads were found).
- **One-line close:** Ask which candidate to deep-dive (90-day thread audit + priced landing copy) or whether to turn the scan into a recurring Scheduled Task / VPS webhook spec.

---

## Tool Usage Guide

| Tool | When | What to extract |
| :--- | :--- | :--- |
| **Google Search / Web Browsing** | Mode A (URLs / benchmarks) or Mode C (live Reddit, vertical forums, competitor pricing audits) | Retrieve source articles, live complaint threads with real URLs, incumbent pricing, and verified public figures. Never invent URLs or thread metrics. |
| **Google Drive / Google Docs** | First turn if connected and user names a doc/notes (never loop if declined); write only after confirmation | Read notes/transcripts/weekly diff logs; create a new Doc only on explicit request. |
| **Gmail** | First turn if connected and user references an email/newsletter (never loop if declined) | Extract source content. Never send or draft emails unless requested. |

---

## Scope Boundaries & Gotchas

- Route personal-voice drafting/rewriting to `match-my-writing-style`, multi-advisor strategic panels to `get-more-perspectives`, pre-meeting briefs to `prep-for-meetings`, energy-based task triage to `focus-my-energy`, deep vertical-community buyer hunting / Feishu radar setups to `indie-demand-hunter`, and cold-start directory/backlink launch kits to `indie-cold-start-backlinks`.
- **Plain summarization vs. ideation:** If the user only wants a TL;DR or translation, summarize directly instead of forcing Mode A or Mode C.
- **No fabricated threads or stats:** In Mode C, if live search wasn't run or returned no recent threads, say so clearly and output concrete search queries rather than inventing fake Reddit posts or scores.
- **Defensible contrarianism (Mode A):** Never generate inflammatory, unsafe, or factually false claims just to be contrarian.
