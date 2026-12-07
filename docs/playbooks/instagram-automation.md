# Instagram Automation Playbook
**For:** Pankaj Singh — @pankajsinghbargali | Performance marketer (Meta + Google Ads, since 2018) | Luxury real estate, travel, B2B | India NCR
**Contact CTA used in templates:** WhatsApp +91 86077 45499
**Rule of thumb:** Automate publishing and first responses. Never automate pretending to be a person who cares.

> Policy note: Facts below were checked against summaries of Meta's official Instagram / Messaging documentation in December 2026. Anything marked **UNVERIFIED** has not been confirmed on an official Meta page in this draft — check it in Meta Business Help Centre before relying on it. Policies change; re-check quarterly.

---

## 1. What Can Be Automated Safely

Only through **Meta's official API** — meaning tools that connect via Meta login (never your password) to a **Professional (Business/Creator) account**:

- **Scheduling** posts, Reels, carousels and Stories via Meta Business Suite or an official-API scheduler.
- **Comment-to-DM flows:** a user comments a keyword on your post/Reel → the tool sends **one** private DM reply. This is the core lead magnet mechanic for real estate (e.g. comment "PRICE" → DM with brochure link).
- **DM replies inside an open conversation:** quick replies, FAQ menus, ice-breaker questions, and first-response messages when a user messages you first (DM, Story reply, Story mention).
- **Story-reply handling:** auto-acknowledgement + routing to a human.
- **Comment moderation:** hide/delete comments matching spam keywords, auto-reply templates to common public comments.
- **Ads-side automation:** Ads Manager automated rules (pause/scale by CPA/ROAS thresholds), Advantage campaign features — these are Meta's own tools.

> Related: For the paid ads strategy behind these rules, see the ads skills in [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers). For the full real-estate lead system behind the comment-to-DM flows above, see [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation).
- **Reporting pulls:** scheduled exports/dashboards from official-API analytics tools.
- **Lead handoff:** API/webhook push of a qualified DM lead into your CRM/sheet, with an alert to WhatsApp.

## 2. What Must Stay Manual

- First real conversation with a hot lead — site-visit booking, price negotiation, payment/booking discussion.
- Replies to complaints, refund/booking disputes, and anything legal or financial.
- Comments on sensitive posts (someone's personal story, a tragedy, a competitor's post).
- Choosing which user-generated content to repost, and asking that creator's permission.
- Reviewing every scheduled Reel before it publishes (hook, caption, location tag, price accuracy).
- Any reply where the person is clearly distressed, angry, or asking something the template doesn't actually answer.
- Approving new automation flows and reading a sample of automated DMs weekly for quality.

## 3. What Is Banned or Risky — Read This First

**Banned / high ban risk — never do these:**

- Tools that ask for your Instagram **password** and log in as you (browser/phone-emulator bots). This is the pattern behind most action blocks and bans.
- Auto-follow / auto-unfollow, auto-like, auto-comment on strangers' posts — there is no official API endpoint for these; any tool offering them is operating outside Meta's terms.
- **Cold mass DMs** to people who never messaged/commented first. On the official API this is impossible by design; tools claiming it are unofficial.
- Buying followers, likes, comments, or joining engagement pods / like-for-like groups.
- Scraping follower lists, emails or phone numbers from profiles.
- Running multiple fake/secondary accounts to comment on or boost your own posts.
- Identical comment spam pasted across many posts/accounts.

**Risky — avoid or use with extreme care:**

- Aggressive keyword-DM funnels on every single post (looks spammy, trains people to ignore you; use on genuine lead-magnet posts only).
- Third-party "growth" services of any kind, even if they claim to be "manual" — **UNVERIFIED** claims, and you carry the account risk.
- Posting at very high frequency with repetitive content — Meta's spam standards cover high-frequency and repetitive posting, manual or automated.

**Honest warning:** an action block can start as a temporary limit and escalate to permanent loss of @pankajsinghbargali — a handle that carries your name and business. No growth trick is worth that.

## 4. Daily / Weekly / Monthly Rhythm

**Daily (mostly automated, ~15 min human check)**
- Scheduled post/Reel publishes (batch-created weekly).
- Keyword-DM and FAQ automations run; you personally clear the "human needed" inbox queue morning + evening.
- Comment moderation filter runs; you review hidden comments once.

**Weekly (~2–3 hrs, human-led)**
- Batch-shoot and schedule 5–7 Reels/posts for the next week.
- Review automation performance: keyword-DM starts → replies → WhatsApp handoffs → site visits/calls booked.
- Read 10 random automated DM threads end-to-end; fix one weak template.
- Story sequence (poll/Q&A stickers are manual-native features — post them live or scheduled where supported).

**Monthly (~2 hrs)**
- Full funnel audit: reach → profile visits → DM starts → qualified leads → revenue conversations.
- Retire the worst-performing template; test one new lead magnet (checklist, price-trend sheet, itinerary).
- Re-check connected tools still use official Meta login; revoke unused app access in Business Settings.
- Policy re-check: Meta Business Help Centre for messaging/scheduling changes.

## 5. Safe Limits — Verified vs UNVERIFIED

| Item | Status |
|---|---|
| Messaging window: free-form DMs only within **24 hours** of the user's last message/action | Documented in Meta's messaging rules (via official-doc summaries) |
| Private reply to a comment: **exactly 1 DM per comment, within 7 days** of the comment | Documented in Meta's messaging rules (via official-doc summaries) |
| Private replies cap: **750 per hour per account** | Reported from Meta documentation — treat as a ceiling you will never approach, not a target |
| API-published posts: **100 per rolling 24 hours** | Reported from Meta Content Publishing documentation — far above any sane posting cadence |
| Business can **never initiate** a DM conversation; the user must act first | Documented in Meta's messaging rules |
| A "safe" number of manual DMs / comments / follows per day | **UNVERIFIED** — Meta publishes no such number. Any blog quoting one is guessing. Stay at human pace. |
| Story scheduling window in Business Suite | **UNVERIFIED** — Meta does not clearly publish a window; check the scheduler UI at setup |

**Practical cadence for this account (editorial choice, not a platform limit):** 1 post/Reel per day maximum, 3–7 Stories, replies in two human batches a day.

## 6. Ready-to-Use Templates

### Caption structures

**Luxury real estate — Reel (project walkthrough)**
```
[Hook: outcome, not feature] Gurgaon mein ₹[X] Cr ke andar sea-facing jaisa view? Impossible bola tha — phir ye project dekha.

[Value: 3 specifics] • [Tower/possession detail] • [Amenity that matters] • [Distance to a landmark buyers know]

[Proof line] Ye wahi corridor hai jahan last [period] mein prices [verified trend only — no invented %].

[CTA — one only] Comment "PRICE" — full price sheet + floor plans DM kar dunga. Site visit ke liye WhatsApp: +91 86077 45499
```

**Travel — Reel/post**
```
[Hook] Dubai/Bali/Europe in ₹[budget] — possible hai, bas booking ka order sahi hona chahiye.

[Value: 3 steps] 1) Pehle [flights/dates logic] 2) Phir [hotel area logic] 3) Last mein [visa/activities]

[CTA] Comment "ITINERARY" — sample plan DM mein bhej dunga. Custom plan ke liye WhatsApp +91 86077 45499.
```

**B2B / marketing expertise — carousel**
```
Slide 1 (hook): Your Meta Ads aren't broken. Your [landing page / offer / tracking] is.
Slides 2–5: One problem per slide, one fix per slide, with a real (anonymised) example.
Last slide (CTA): I audit one account a week in detail. Comment "AUDIT" or WhatsApp +91 86077 45499.
```

### DM reply starters (user messages first / keyword flow)

- Keyword DM (real estate): `Hi [Name], thanks for commenting! Ye raha [Project] ka price sheet + floor plan: [link]. Ek quick sawal — ye khud ke liye hai ya investment ke liye? Us hisaab se best unit suggest karunga.`
- Keyword DM (travel): `Hi [Name], ye raha sample [Destination] itinerary: [link]. Travel dates approx kab ke hain? Dates milte hi budget-accurate version bana dunga.`
- First response, generic DM: `Hi, Pankaj's team here. Thanks for reaching out 🙏 Aapka sawal [property/travel/ads] ke baare mein hai? Ek line mein bata dijiye, main sahi details bhejta hoon.`
- After-hours auto-reply: `Thanks for your message! Abhi team offline hai — subah 10 baje tak personal reply milega. Urgent hai to WhatsApp kar dijiye: +91 86077 45499.`

### Comment reply templates

- Price query: `@user Price comment mein nahi, DM mein bhej raha hoon — full sheet ke saath, taaki comparison easy ho. Check your DMs 📩`
- "Location?" : `@user [Area, City] — landmark: [X]. Exact location pin DM kar diya hai.`
- Praise: `@user Thank you! 🙏 Isi project ke [next part] ki video kal aa rahi hai.`
- Negative/sceptical: `@user Valid point. [One factual line answering it]. Aur detail chahiye to DM open hai — no pressure.`
- Spammy self-promo from others: hide via moderation filter; do not engage.

### CTA patterns (rotate, one per post)

- Comment-keyword → DM (lead magnet posts only)
- "WhatsApp pe 'Hi' bhej dijiye, brochure wahi milega: +91 86077 45499"
- Save-this-post CTA for checklists ("Ye checklist save kar lo — site visit pe kaam aayegi")
- Poll sticker → DM follow-up manually to people who voted with intent
- Profile-link CTA only when the link truly matches the post's promise

## 7. Tool Suggestions by Job (no prices — see separate tools guide)

| Job | Tool types / examples |
|---|---|
| Scheduling | Meta Business Suite (native, first choice); Later, Buffer, Hootsuite, Metricool (official-API schedulers) |
| DM automation | ManyChat or similar Meta-approved messaging platforms that connect via Meta login and support keyword private replies + 24-hr window rules |
| Comment moderation | Meta Business Suite inbox filters; messaging platform's built-in moderation |
| Analytics | Meta Business Suite Insights; Metricool / Hootsuite analytics (official API) |
| Lead capture | CRM/sheet integration via the messaging platform's native integrations or Make/Zapier webhooks |
| Ads automation | Meta Ads Manager automated rules (native) |

Selection test for any tool: (1) connects via Meta login, never asks your password; (2) names the official API; (3) respects the 24-hr window and one-private-reply rule automatically.

## 8. Starter 4-Week Rollout Checklist

**Week 1 — Foundation**
- [ ] Confirm account is Professional and connected to a Facebook Page + Business Suite
- [ ] Enable two-factor authentication; audit and revoke unknown app access
- [ ] Set up Business Suite inbox: instant reply, away message, 5 saved FAQ replies
- [ ] Schedule (don't yet automate DMs): 5 posts for the week

**Week 2 — First safe automation**
- [ ] Connect one Meta-approved DM tool via Meta login
- [ ] Build ONE keyword flow (real-estate price sheet) with human-handoff button
- [ ] Test the flow end-to-end from a personal account; check 24-hr window behaviour
- [ ] Turn on comment keyword moderation list

**Week 3 — Expand carefully**
- [ ] Add travel itinerary keyword flow + Story-reply acknowledgement
- [ ] Connect lead handoff to sheet/CRM; daily 15-min human inbox routine starts
- [ ] Read 10 automated threads; rewrite the weakest reply

**Week 4 — Measure and lock**
- [ ] Review funnel numbers (DM starts → qualified → WhatsApp/site-visit)
- [ ] Keep only flows with real lead quality; delete vanity automations
- [ ] Document final template set; set monthly policy + access re-check reminder
