# X (Twitter) Automation Playbook
**For:** Pankaj Singh | Performance marketer (Meta + Google Ads, since 2018) | Luxury real estate, travel, B2B | India NCR
**Rule of thumb:** Automate what you publish. Never automate how you interact with people — X's rules say almost exactly that.

> Policy note: Checked against summaries of X's Automation Rules (updated April 2026) and developer documentation in December 2026. X's API pricing and limits change frequently — anything marked **UNVERIFIED** must be re-checked in X's developer docs before you build on it. Pricing is deliberately not covered here (see separate tools guide), including X API costs.

---

## 1. What Can Be Automated Safely

Through the **official X API** — i.e. scheduling/publishing tools you authorise via OAuth (never your password, never website scripting):

- **Scheduling posts** (single posts and threads you wrote) via X's native composer/scheduler where available, or an API-based scheduler.
- **Automated posts from your own data/sources** — e.g. a new blog/video published → one announcement post; a daily market note generated from data you own and are authorised to publish, with varied wording each time.
- **Automated reposts/quotes in moderation** for informational purposes — sparingly, never in bulk.
- **Opt-in automated replies:** a reply to a user who has engaged first (replied to you / clearly asked), limited to **one automated reply per interaction**, with a clear way to opt out.
- **DM handling support:** triage, saved replies and routing for conversations users start with you (keep the substance human — see Section 2).
- **Analytics/reporting pulls** via the API or native X Analytics: post performance, follower quality, link clicks.
- **Monitoring workflows (off-platform alerts):** keyword/mention alerts delivered to you so *you* can respond personally.
- **Content ops automation:** draft queues, posting-time reminders, thread-formatting and image-resizing tools that prepare posts you then approve.

## 2. What Must Stay Manual

- Replies to real people — prospects, recruiters, journalists, peers. Especially anyone senior whose relationship has value.
- Quote-post commentary and replies in live industry conversations (ad-platform changes, NCR real-estate news) — timing and judgement are the value.
- Handling criticism of you, a client, or a listing — never let a template answer a public complaint.
- Following/unfollowing decisions, list building, and who to engage with.
- Reviewing every scheduled post before it publishes (facts, prices, links, no accidental duplicate).
- Any automated-reply flow's wording approval, and a weekly read of what it actually sent.
- Crisis/news moments: pause all scheduled promotional posts manually when a major negative event makes them tone-deaf.

## 3. What Is Banned or Risky — Read This First

**Prohibited under X's Automation Rules / spam policies:**

- **Automated likes** — prohibited in any amount. Also automated hiding of replies.
- **Bulk, aggressive or indiscriminate following/unfollowing**, and bulk-adding users to lists.
- **Scripting the X website** (browser bots, logged-in automation) instead of the API — X states this may result in permanent suspension.
- **Duplicate or substantially similar posts** — on one account or across multiple accounts you run. This kills the classic "same post every day" and "same post on 5 brand accounts" playbooks; X's API can reject duplicate text outright.
- **Automated posting about trending topics** to manipulate trends; spam patterns around trends/hashtags, including excessive unrelated hashtags.
- **Unsolicited automated @mentions/replies** — automated replies are only allowed on an opt-in / user-engaged-first basis, one per interaction, with opt-out honoured.
- **AI-powered reply bots without approval:** brand/advertiser auto-response campaigns and AI reply bots require X's prior written approval per its automation rules.
- Misleading links (deceptive redirects through ad/landing pages), buying followers/engagement, running fake or duplicative accounts (X permits multiple accounts only for different, non-duplicative purposes).
- Operating an automated account without the required transparency: automated accounts must use the **Automated profile label**, state in the bio that they're automated and who operates them, and link to a human-run account. (A personal brand account like Pankaj's should simply not present automation as a person.)

**Risky:**
- RSS-to-post firehoses with no editing — technically permitted for authorised content, practically reads as spam and earns unfollows/filters.
- Scheduling tools that ask for your password or use website scripting — same category as bots, whatever they call themselves.
- High-frequency posting bursts; X filters spam-like behaviour from search and can suspend accounts for it.
- Engagement-bait threads copied across days with light word swaps ("substantially similar" is the test, not identical text).

## 4. Daily / Weekly / Monthly Rhythm

**Daily (~20 min human + scheduled publishing)**
- 1–3 posts publish from the schedule (mix: one insight thread or post, one observation/reply-led post, optionally one link post).
- Two manual engagement windows: reply to mentions, join 2–3 real conversations in marketing/real-estate circles.
- Clear mention alerts personally; check no scheduled post clashes with the day's news.

**Weekly (~2 hrs)**
- Write the week's posts/threads in one sitting; schedule via API-based tool; vary wording — never reuse a post verbatim.
- Review analytics: which topics earned profile clicks, follows from marketers/founders/recruiters, and WhatsApp enquiries.
- One longer thread repurposing a proven Instagram/YouTube idea — rewritten for X, not cross-posted identically.
- Read a sample of any opt-in auto-replies sent; prune the flow if quality slipped.

**Monthly (~1–2 hrs)**
- Audit authorised apps in X Settings; revoke anything unused or password-based.
- Review API/tool status against current X developer docs (limits and tiers change often).
- Follower-quality review: real industry audience vs noise; adjust topics accordingly.
- Policy re-check: X Automation Rules + spam/platform-manipulation pages.

## 5. Safe Limits — Verified vs UNVERIFIED

| Item | Status |
|---|---|
| Automated likes / bulk follows | **Prohibited** — Automation Rules, no safe amount |
| Automated replies | Allowed **only** opt-in / after user engages, **one per interaction**, opt-out required |
| Duplicate/substantially similar posts | **Prohibited**, including across your own multiple accounts |
| API post creation rate limit: reported **100 requests per 15 minutes per user** (app-level cap also applies) | Reported from X developer documentation via secondary summaries — **re-check in current X docs; treat as UNVERIFIED for planning** and stay far below it |
| Account daily posting/reply/DM/follow caps quoted by blogs (various numbers by verification status) | **UNVERIFIED** — figures circulate from secondary sources and change; do not plan around them. Human cadence (Section 4) sits far below any plausible cap |
| Multiple accounts | Up to a limited number permitted only for **different, non-duplicative** purposes (exact current number **UNVERIFIED** in this draft) |
| Automated account labelling | Required for automated accounts: label + bio disclosure + operator link |

**Practical cadence (editorial choice, not a platform limit):** 1–3 posts/day, replies in two human windows, zero automated engagement.

## 6. Ready-to-Use Templates

### Post / thread structures

**Ad-lesson thread (B2B authority)**

> Related: For deeper paid ads skills behind these threads, see [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers).
```
Post 1 (hook): 7 saal Meta Ads chalane ke baad, ek galti jo main aaj bhi har dusre account mein dekhta hoon: [mistake]. Thread 🧵
Post 2–4: The mistake, why it happens, the fix — one idea per post, with a number where you honestly have one.
Final post (CTA): Main Pankaj — performance marketer, NCR. Real estate / travel / B2B brands ke liye Meta + Google Ads. Kaam ki baat ho to WhatsApp: +91 86077 45499.
```

**Real-estate market note (single post)**

> Related: For the full real-estate system behind these market notes, see [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation).
```
[Area], [City]: [one verified observation — new launch / price move / infrastructure update].
Iska matlab buyers ke liye: [one line].
Main is corridor ko track karta hoon — site-level details chahiye to reply karo, bhej dunga.
```
*Post each market note in fresh wording. Never schedule the same note twice.*

**Travel insight post**
```
[Destination] jaane wale sabse zyada paisa [flights/hotel area/transfers] pe waste karte hain.
Sahi order: [1 line]. Itna simple hai — aur itna hi miss hota hai.
```

**Job-search / expertise post**
```
Performance marketing mein "experience" ka matlab years nahi hai.
Matlab hai: kitne budget pe, kis CPL pe, aur galti hui to kitni jaldi pakdi.
[1 line personal proof point]
```

### Reply starters (manual, or the single permitted opt-in auto-reply)

- Opt-in auto-reply (only where a user engaged first, e.g. replied asking for a link): `Thanks for asking! Ye raha [resource]: [link]. Aur sawal ho to yahi reply kar dijiye — main personally padhta hoon. Stop karna ho to bas "stop" likh dijiye.` *(One per interaction; honour opt-outs immediately.)*
- Manual reply to a lead: `Hi [Name], detail bhej raha hoon yahi — [one line]. Proper quote/plan ke liye WhatsApp pe aana easy rahega: +91 86077 45499.`
- Reply to a peer's good point: `[Name], ye wala angle miss kar diya tha maine — khaaskar [specific]. Adding: [your data point].`
- Reply to criticism: `Fair point. Meri post ka basis [source/context] tha. Aapka experience alag raha hai to sunna chahunga — seriously.`

### Comment-equivalent: quote-post patterns

- Add-value quote: quote a news/peer post + one specific implication for NCR buyers or advertisers. Never quote with just "This. 👇" or an emoji.
- Never automate quote-posting of strangers' content at volume (bulk reposting risk).

### CTA patterns (rotate; max one per post)

- Reply-based: "Reply 'AUDIT' — main ek common galti ki checklist bhej dunga." *(Fulfil manually or via the single opt-in auto-reply only.)*
- WhatsApp: "Serious enquiry? WhatsApp +91 86077 45499 — X pe lambi baat mushkil hai."
- Follow-for-series: only when the series is real and continuing.

## 7. Tool Suggestions by Job (no prices — see separate tools guide)

| Job | Tool types / examples |
|---|---|
| Scheduling | X native scheduler; Typefully / Hypefury / Buffer / Hootsuite — only tools that publish via the official X API with OAuth |
| Thread drafting | Typefully-type editors, or any off-platform doc tool |
| Analytics | X Analytics (native); API-based dashboards in your scheduler |
| Monitoring/alerts | Native X notifications + saved searches; mention-alert features in API-based tools |
| DM support | Native inbox + saved replies (human-sent) |
| Explicitly NOT recommended | Browser-automation bots, auto-like/follow tools, engagement pods, follower sellers, website scrapers |

Selection test: OAuth login only (never password), official API stated clearly, no automated likes/follows/mentions in its feature list.

## 8. Starter 4-Week Rollout Checklist

**Week 1 — Foundation**
- [ ] Settings audit: revoke every authorised app you don't recognise; enable 2FA
- [ ] Bio fixed: who you are, NCR, specialisms; WhatsApp/contact route clear
- [ ] Choose one API-based scheduler (OAuth test: it must never ask your password)

**Week 2 — Scheduling only**
- [ ] Write and schedule 10–14 posts (varied wording, no repeats); no other automation live
- [ ] Start the two daily manual engagement windows
- [ ] Set mention alerts so real conversations reach you fast

**Week 3 — One careful flow**
- [ ] If (and only if) a post series needs it, set up ONE opt-in auto-reply flow: user engages first → one reply → opt-out line included
- [ ] Test it yourself; read every sent reply this week
- [ ] Kill any tool/feature that touches likes, follows or mentions

**Week 4 — Measure and lock**
- [ ] Review: profile clicks, quality follows, WhatsApp enquiries per topic — not raw impressions
- [ ] Document your red lines + authorised-app list
- [ ] Set monthly reminder: X developer-docs limit check + Automation Rules re-read (they change often)
