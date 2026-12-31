---
name: indie-demand-hunter
description: >-
  Demand-first product discovery, vertical community buyer hunting, and 7-day
  pre-code validation workflow for solo indie developers. Use when the user
  wants to find real paying market pain points before writing code, mine Reddit
  or niche forums for customer complaints, score and filter micro-SaaS ideas,
  find real buyers or organic reply opportunities for an existing tool, design
  a 7-day validation test, promote a product whose backend is still unfinished,
  or set up recurring demand-monitoring prompts and webhook digests.
---

# Indie Demand Hunter

Find verified paying pain points, filter out weak product ideas, and locate real buyers in vertical communities before committing weeks to backend engineering.

## When to Use

- The user wants to discover real market demands or micro-SaaS opportunities instead of building first and searching for users later.
- The user wants to scan Reddit, vertical forums, or X for live user complaints, score them consistently, and spot recurring patterns.
- The user already has a tool or MVP and wants to find target buyers, draft non-spammy community replies, or promote safely while the backend is incomplete.
- The user wants a 7-day pre-code validation plan, a Go/No-Go screening rubric, or an automated weekly demand radar (scheduled agent prompt or self-hosted webhook script).

## Core Principle: Demand First, Code Second

Never treat developer intuition, polite compliments, or free waitlist signups as demand validation. Real demand requires visible substitution cost (people already paying for expensive/clunky tools or burning hours weekly on manual work) and a reachable group of buyers willing to pay a small pilot fee or hand over real messy data before the full software exists.

## Workflow

Identify which mode matches the user's goal (or combine Mode A and Mode C when exploring from scratch):

### Mode A: New Demand Discovery (Find Pain Points Before Coding)

1. **Choose vertical communities over indie-dev echo chambers:**
   - Avoid relying only on saturated builder subreddits (`r/SaaS`, `r/SideProjects`, `r/indiehackers`). Prioritize role-specific or vertical communities where actual buyers complain about daily operational friction (for example, bookkeeping, e-commerce ops, payment disputes, agency delivery, logistics, clinics, or automation forums).
   - Split sources by role: use Reddit and niche industry forums to find real buyer complaints; use X to gauge competitor density and seller noise. Exclude vendor self-promotion posts.

2. **Hunt for high-intent complaint patterns:**
   - Search recent threads (past 7 to 30 days) matching phrases like `"is there a tool that"`, `"I'd pay for"`, `"too expensive"`, `"bill jumped"`, `"manual spreadsheet"`, `"alternative to"`, or specific error codes and policy changes.

3. **Apply the 4 Hard Screening Gates (kill or pivot if any fails):**
   - **Substitution cost:** Are target users already paying for overpriced/clunky software or spending 2+ hours per week doing repetitive manual work?
   - **Recurring buyer role:** Does the target persona face this problem weekly or monthly (agencies, bookkeepers, operators, active merchants) rather than once a year?
   - **Low external approval wall:** Can a solo developer ship and deliver value via code, local processing, or standard APIs without heavy third-party approvals (regulated licenses, payment custody, or strict enterprise platform vetting)?
   - **30-person reachability test:** Can you manually list 30 real accounts complaining about this exact issue in the last 30 days? If not, distribution will stall.

4. **Score each candidate on the fixed 20-point rubric:**
   - **Demand Intensity (0-8):** Complaint frequency, engagement, urgency, and explicit mention of budget or willingness to pay.
   - **Competition Headroom (0-6):** Fewer or widely disliked/overpriced incumbents score higher; crowded free-tier commodities score lower.
   - **Solo MVP Feasibility (0-6):** Buildable by one developer with AI in 1-3 weeks without ongoing compliance or manual custody overhead.
   - Tag single-thread observations as `[Unverified]`. Highlight pain points independently confirmed across two platforms.

### Mode B: Buyer & Promotion Radar (For an Existing Product)

1. **Map two buyer layers before hunting:**
   - Separate **front-door free tool users** (searchers solving an immediate calculation, lint, format, or troubleshooting task) from **back-door paying customers** (teams switching off expensive incumbents, upgrading from manual workflows, or buying setup + lightweight software).
   - Explicitly list **non-customers to ignore** (grey-hat spammers, zero-budget hobbyists, or hyper-commoditized segments) so outreach stays focused.

2. **Score live threads on the 20-point buyer rubric:**
   - **Pain Urgency (0-8):** Active outage, surprise invoice spike, policy shift, or urgent migration request.
   - **Switching / Budget Intent (0-6):** Mentions current vendor spend, volume, or desire to switch.
   - **Product / Free-Tool Fit (0-6):** Directly solvable by the user's free browser-local tool, guide, or core workflow.

3. **Draft human-in-the-loop replies (never auto-post):**
   - Structure every reply as **80% direct help** (exact math, root-cause explanation, or fix steps) + **20% soft mention** of a relevant free no-login tool or guide.
   - Always stop at draft stage. Require the user to review and post manually to protect community accounts from spam bans.

4. **Promote safely when the backend is unfinished:**
   - Lead publicly with 100% working front-door assets (browser-local utilities, calculators, linters, troubleshooting guides).
   - Put an honest buffer in front of unfinished backend flows: either replace live checkout/console CTAs with an **Early Access intake** (collect email + volume + primary pain) or label the app clearly as an **Interactive Beta Sandbox**. Never let visitors hit fake stub data or unhandled live API errors unexpectedly.

5. **Win against open-source / self-hosted competitors (4 positioning wedges):**
   - Never fight OSS tools or `$9–$12/mo` raw wrappers on bare plumbing price. Let hobbyist self-hosters use OSS; sell to the 85%+ commercial buyers who will not maintain Docker/Supabase/webhooks.
   - Differentiate on: **(1) Turnkey zero-ops setup**, **(2) Business-layer outcomes** (rate-limit/cooldown guardrails, cost-spike alerts, compliance linters, client-ready PDFs), **(3) 100% local/offline privacy** (zero cloud upload for sensitive files), and **(4) Localized concierge onboarding** (e.g., selling a **software + one-time setup bundle** to SMBs for fast first cash flow).

### Vertical Community Directory (Starting Points Beyond `r/SaaS`)

Pick communities matching the target buyer's job function, and pair with `site:reddit.com/r/...` + Google's `Past week` filter for fast manual scans:
- **E-commerce & Ad Operators:** `r/shopify`, `r/ecommerce`, `r/woocommerce`, `r/dropshipping`, `r/FulfillmentByAmazon`, `r/FacebookAds`, `r/DigitalMarketing`, Shopify Community (`community.shopify.com`)
- **Finance, Billing & Small Business Ops:** `r/Bookkeeping`, `r/smallbusiness`, `r/stripe`, `r/Entrepreneur`
- **Automation, Messaging & API Buyers:** `r/n8n`, `r/Make`, `r/zapier`, `r/WhatsappBusinessAPI`, `r/selfhosted`, n8n Community (`community.n8n.io`), Meta Developer Community Forum
- **Chinese Cross-Border & Indie Channels (Fastest First Revenue for CN Builders):** Xiaohongshu (search incumbent pain / ban / pricing keywords), CN X (cross-border / indie dev circles), V2EX, cross-border seller forums

### Mode C: 7-Day Pre-Code Validation Plan

When the user picks 1-2 shortlisted demands, generate a concrete 7-day execution plan with zero backend coding:

- **Days 1-2 (Voice-of-Customer Mining):** Read 30-90 days of vertical complaints, log current tools, pricing, and exact failure steps, and contact 10-15 recent posters for brief context.
- **Days 3-4 (Priced Smoke Test):** Build a single-page landing page plus a short clickable prototype or 30-second demo. Display real pricing on Day 1 to test price resistance instead of collecting free waitlist emails.
- **Days 5-6 (Concierge MVP):** Offer to run the workflow manually or with a quick local script on a prospect's real sanitized file/case for a small pilot fee. Willingness to send real messy data is the strongest signal.
- **Day 7 (Go / No-Go Gate):** Proceed to build the productized MVP only if at least 3 strangers pay a pilot fee, put down a deposit, or send real work data to process. Otherwise kill the idea at zero sunk cost and test the next candidate.

### Optional: Recurring Radar & Webhook Digest Setup

When the user wants weekly automation:

- **Scheduled AI Task (e.g., Gemini Scheduled Tasks):** Provide a reusable weekly prompt with fixed subreddit/forum targets, the 20-point rubric, cross-week diff instructions ("highlight newly emerged or rising pain points; reply 'No new high-intent leads this week' if none score >= 12"), and the strict "drafts only, never auto-post" rule. Note capability boundaries clearly: strong on Reddit and public forums via Search, weaker on real-time X firehose, cannot directly send HTTP POST webhooks to Feishu/Slack, and runs best off-peak (e.g., Monday 08:00 local time) to conserve usage limits.
- **Self-Hosted VPS Cron + Feishu/Slack/Telegram Webhook (Zero Quota Limit):**
  - Fetch public Reddit `.json`/`.rss` endpoints on a schedule, deduplicate against prior state, score/filter, and POST a structured card/digest to a webhook.
  - **Feishu Custom Bot setup checklist:** Create a dedicated group chat (Feishu custom bots cannot be added to 1:1 DMs) → Group Settings (`...`) → Group Bots → Add Custom Bot → enable **Custom Keyword** or **HMAC-SHA256 Signature (`Secret`)** → copy the `https://open.feishu.cn/open-apis/bot/v2/hook/...` URL into server `.env` only (never commit URLs or secrets to Git). Use Feishu Open Platform apps only later if writing records into Feishu Bitable CRM.

## Output Format

1. **Ranked Demand / Lead Table (20-point rubric):** Include score, source and date, real user pain summary, target paying role, and verified thread URL (when retrieved via live search) or exact search queries to run manually.
2. **Gate Check & Non-Customer Filter:** Call out which ideas pass all 4 screening gates and which look tempting but hide approval walls, one-off usage, or low-margin traps.
3. **Actionable Next Step:** Deliver either 2-3 copy-ready non-spammy reply drafts (Mode B) or a concrete 7-day validation checklist with first-outreach message templates (Mode A/C).

## Gotchas

- **Never fabricate Reddit threads, URLs, or upvote counts:** Only cite links and metrics retrieved in the current session; otherwise provide exact search queries (`site:reddit.com/r/...`) for the user to verify.
- **Do not confuse content remixing with product demand hunting:** If the user only wants 5 writing angles from an existing article or note, use `generate-fresh-ideas` instead.
- **Keep cross-week scoring fixed:** Changing rubric weights between runs breaks week-over-week comparison.
- **Protect account health and secrets:** Never recommend automated Reddit/X reply bots, and remind users to store webhook URLs and signing secrets only in environment variables.
