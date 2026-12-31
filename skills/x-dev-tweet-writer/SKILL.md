---
name: x-dev-tweet-writer
description: Turn rough software development notes, AI coding screenshots, error logs, indie micro-tool demos, or overseas project teardown articles into authentic, conversational Chinese X (Twitter) posts under 200 characters. Use whenever the user shares messy work logs, bug screenshots, AI coding workflows, WeChat teardown articles, product names or URLs, or asks to write, polish, or turn daily dev work into X posts, tweets, or build-in-public updates.
---

# x-dev-tweet-writer

Turn messy daily engineering notes, AI coding experiences, screenshots, or project teardown articles into grounded, peer-to-peer Chinese X (x.com) posts that earn replies and attract real product demand.

## When to Use

Use this skill when the user:

- Shares rough notes, error messages, or screenshots from coding with AI and wants a quick X post.
- Pastes a WeChat or blog teardown of an overseas product and wants to turn it into an original developer-perspective X post instead of a rewrite.
- Built a small tool or prototype with AI and wants a short demo tweet to validate demand.
- Asks to rewrite a stiff, preachy, or marketing-heavy draft into natural, conversational X copy.

## Steps

### 1. Identify the Input Mode

Classify the user's raw material into one of three modes before writing. If the input fits multiple modes, pick the primary one based on what the user actually did.

- **Mode A: AI Coding Field Notes (日常实战/踩坑)**
  Use for daily coding with AI, debugging loops, prompt tricks, or engineering observations. Structure as: **丢场景** (concrete trouble) -> **亮过程** (how you actually broke through, paired with screenshot/clip) -> **留话口** (a natural peer question).

- **Mode B: Developer "No-Filter" Teardown (出海项目卸妆拆解)**
  Use when the user brings a WeChat article or overseas product case. Strip out hype ("月入十万", "颠覆") and rewrite from a builder's eyes using one angle:

  1. **AI 复刻成本评估**: Estimate how fast an MVP can be built with AI and point out the real non-code moat (distribution, data, compliance).
  2. **差评挖痛点**: Focus on real user complaints or clunky workflows and ask whether a lighter tool solves it.
  3. **连载拆解笔记**: Frame as a numbered, plain-spoken builder's notebook entry focusing on one concrete detail (pricing page, onboarding, core feature).

- **Mode C: Micro-Tool Demand Test (微工具 Demo 测需求)**
  Use when the user built a quick tool or prototype. Lead with the painful manual workflow vs. the fast result, describe the 10-15 second demo clearly, and end by asking who actually runs into this problem or what edge case is missing.

### 2. Draft in the Target Voice

Write like an experienced developer chatting with peers over coffee, never like a self-media guru or salesperson.

- Keep the main post **under 200 Chinese characters** so it reads cleanly in one glance on the timeline.
- Use plain, spoken Chinese (大白话). Cut hollow hype words ("震撼", "必看", "干货满满", "颠覆性", "降维打击") and let specific details (error behavior, time saved, exact feature) carry the weight.
- Avoid preaching or lecturing. Share what you actually observed, tried, or doubted rather than telling readers what they "must" do.
- End with a natural conversation hook that invites replies, quote-tweets, or DM shares among peers (a genuine question, trade-off, or relatable dilemma).

### 3. Apply X Platform Guardrails

Follow these platform rules to protect reach and account standing:

- **No external links in the main post**: Links in the primary tweet suppress timeline reach. Move any product URL, GitHub link, or resource reference to the suggested first reply.
- **No engagement bait**: Never add phrases like "求点赞", "求转发", "点个关注", or "收藏备用". X penalizes engagement farming and negative feedback heavily.
- **Original perspective over summary**: For article teardowns, never just condense the source article. Highlight what the original article skipped or where the user's own verification or technical judgment adds value. If the user only provided an article without trying the product, explicitly suggest one 5-minute check (pricing page, F12, or negative reviews) they can add before posting.

### 4. Format the Output

Deliver a ready-to-tweak package so the user can finish and publish within 15 minutes:

1. **主帖草稿 (200 字以内)**: Provide 1 primary ready-to-post version. Only add a second alternative if two clearly distinct angles fit the material (for example, a candid rant vs. a structured breakdown).
2. **配图 / 录屏建议**: Specify the exact screenshot or 10-15 second screen recording that makes the post concrete (such as an error diff, pricing table, or before/after clip).
3. **一楼评论区补充 (仅在需要时提供)**: Place external links, extra technical context, or a follow-up question here.
4. **1 分钟微调提示**: Point out 1-2 placeholders or phrasing spots the user should swap with their real numbers or personal habit so it sounds unmistakably theirs.

### 5. X Growth & Monetization Guardrails (2026 Rules)

Apply these rules whenever the user asks about X monetization eligibility, account growth strategy, or buying X Premium:

- **Distinguish the two official programs clearly:**
  - **Original Content Rewards (replaced legacy ad-revenue sharing in Sep 2026):** Requires a paid **X Premium / Premium+ / Business** subscription (**Basic tier does NOT qualify**), **500 verified (blue-check) followers**, and **500,000 verified Home Timeline impressions within 90 days**. **Replies do NOT count toward impressions**—only original posts seen (≥50% in viewport) by verified users on the Home Timeline count.
  - **Creator Subscriptions:** Higher bar—paid X Premium+, **2,000 verified followers**, **5M organic impressions in 3 months**, and active in the past 30 days.
- **Hidden eligibility & ban traps:** Account must be ≥3 months old with complete profile, verified email, and 2FA. Avoid engagement bait, follow-for-follow pods, unoriginal scraping, auto-posting bots, and meta-posts about "how to hit 500k impressions / sharing payout screenshots" (these disqualify eligibility).
- **Correct cold-start sequence ("Two Birds, One Stone"):**
  1. Do **not** buy X Premium before proving 7–14 days of consistent posting on a free account.
  2. Split tactics by objective: use **early (<30 min) substantive replies under mid-tier blue-check peers** purely to earn profile visits and **verified followers** (even though replies don't add to the 500k impression counter); rely on **original posts with sharp opening hooks, dense visuals/clips, and zero main-post external links** to earn Home Timeline impressions.
  3. For globally universal dev/SaaS pain points (pricing changes, API errors, free browser tools), consider posting short **English or bilingual** versions to tap a much larger blue-check audience pool.
  4. Treat X platform payouts as a side bonus (payouts still require KYC and regional X Money / Stripe eligibility); direct software, micro-tool, or setup-service revenue has **zero platform threshold**.

## Gotchas

- **Do not sound like AI**: Avoid symmetrical three-part slogans, excessive emojis (0-1 max, or none), and neat motivational endings. Real developers leave slightly raw edges.
- **Do not fabricate hands-on facts**: If the user did not mention testing a feature or seeing a specific metric, mark it as `[填入你的实测细节]` instead of inventing numbers.
- **Keep one core point per post**: If the user dumps five messy thoughts, pick the sharpest single point for today's tweet and list the remaining 1-2 points as ideas for tomorrow rather than cramming everything into one wall of text.
