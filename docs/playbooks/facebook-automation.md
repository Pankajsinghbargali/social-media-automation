# Facebook Automation Playbook
**For:** Pankaj Singh | Performance marketer (Meta + Google Ads, since 2018) | Luxury real estate, travel, B2B | India NCR
**Contact CTA used in templates:** WhatsApp +91 86077 45499
**Rule of thumb:** Facebook Pages automate well through Meta's own tools. Personal profiles and Groups barely automate at all — plan around that, don't fight it.

> Policy note: Checked against summaries of Meta's Terms, Community Standards (Spam) and Business Suite documentation in December 2026. Anything marked **UNVERIFIED** is not confirmed on an official Meta page in this draft.

---

## 1. What Can Be Automated Safely

Through **Meta Business Suite / official Graph & Messenger APIs** and Meta-approved tools, on a **Page** (not a personal profile):

- **Scheduling** Page posts, Reels and Stories in Meta Business Suite or an official-API scheduler.
- **Inbox automations (Business Suite):** instant reply, away message, FAQ / commonly asked questions, and greeting flows in Messenger.
- **Messenger flows via approved platforms:** keyword replies, brochure/price-list delivery, lead-qualification questions, human handoff — for users who message the Page first.
- **Comment moderation:** keyword filters, auto-hide likely spam, profanity filter, prioritising unanswered comments.
- **Ads automation (the big one for a performance marketer):** Ads Manager automated rules (pause on CPA threshold, scale budget on ROAS, schedule-based on/off), Advantage+ features, scheduled reporting.

> Related: For the paid ads strategy behind these rules, see the ads skills in [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers). For RERA-checked listings and the full real-estate lead follow-up system, see [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation).
- **Cross-posting** Page content to a linked Instagram professional account via Business Suite.
- **Lead Ads follow-up:** webhook/CRM sync of Lead Ads submissions, instant WhatsApp/email follow-up triggered by a genuine form submission.
- **Reporting:** scheduled Insights exports and dashboard pulls via official API tools.

## 2. What Must Stay Manual

- All activity in **Groups you don't admin via API routes** — and even in groups you admin, posting and member interaction should be human (see Section 3).
- Personal-profile posting and networking — no legitimate scheduling/automation route exists for profiles; do it in the app.
- Messenger conversations once a lead is warm: site-visit fixing, itinerary customisation, negotiation, payment/booking steps.
- Handling angry customers, refund disputes, and misinformation about your listings/prices.
- Reviewing every scheduled post for price, possession date, RERA/project facts (real estate) and fare/visa facts (travel) before it goes live.
- Approving group member requests and handling group conflicts, if you run a group.
- Responding personally to high-value comments (brokers, partners, past clients).

## 3. What Is Banned or Risky — Read This First

**Banned / high risk:**

- **Posting to Groups via third-party tools.** Meta removed the `publish_to_groups` API permission in April 2024 — no outside app has a sanctioned route to post into groups. Tools still offering it use browser/session automation: unofficial and risky.
- **Posting to personal profiles via tools.** Meta removed profile publishing permission years ago; any tool claiming it is not using the official API.
- Mass unsolicited Messenger messages to people who never contacted the Page; buying "Messenger lists".
- Fake likes/followers/comments, engagement pods, like-exchange networks — Meta's spam and inauthentic-behaviour standards cover this, manual or automated.
- Posting or engaging **at very high frequency**, or posting repetitive identical content across many Pages/groups — explicitly covered by Meta's spam standard, and restrictions can apply at lower frequencies when other spam signals are present.
- Auto-adding people to groups, mass friend requests, fake accounts, and Page-like manipulation.
- Scraping profiles/groups for emails or phone numbers; unauthorised automated data collection breaches Meta's Terms.
- Misleading real-estate/travel claims (fake prices, "government approved" without basis, guaranteed-return language) — both a platform and an Indian advertising/RERA compliance risk.

**Risky:**
- Identical posts blasted to many groups manually in minutes — even by hand, this pattern reads as spam.
- Chatbot flows that trap users (no human option) or keep messaging outside the allowed window (see limits).
- Third-party tools that ask for your personal Facebook password instead of Business Suite / Meta login with scoped permissions.

## 4. Daily / Weekly / Monthly Rhythm

**Daily (automated + ~20 min human)**
- Scheduled Page post/Reel publishes; Lead Ads sync runs.
- Inbox automations handle FAQs; you clear the human queue twice a day.
- Ads automated rules run (they work continuously — your job is the daily exception check: anything paused/scaled wrongly?).

**Weekly (~2–3 hrs)**
- Batch-create and schedule 5–7 Page posts/Reels (reuse Instagram winners, re-cut natively).
- One genuine, manual group contribution in relevant NCR real-estate / travel / marketing groups (value post or helpful answer — not a listing blast).
- Review Messenger flow drop-offs; fix the step where leads stop replying.
- Review Ads rules performance; adjust thresholds deliberately, not reactively.

**Monthly (~2 hrs)**
- Page + Ads full review: cost per qualified lead by campaign and by automation flow.
- Audit Page roles and Business Suite app access; remove ex-staff/unused tools.
- Refresh FAQ automation answers (prices, offers, office/site addresses change).
- Policy re-check: Meta Community Standards (Spam) + Business Help Centre.

## 5. Safe Limits — Verified vs UNVERIFIED

| Item | Status |
|---|---|
| Page post scheduling in Business Suite: reported window **20 minutes to 29 days** ahead | Reported from Meta Help documentation via secondary summaries — confirm in the scheduler UI |
| Groups API posting by third-party apps | **Removed (April 2024)** — no sanctioned route exists |
| Personal profile posting by third-party apps | **Not available** via official API |
| Messenger messaging windows / tags for Page messaging | Governed by Meta's Messenger Platform policy — exact current windows **UNVERIFIED in this draft**; read the policy inside your messaging tool at setup and follow its enforced rules |
| A published "safe" number of posts/comments/messages per day | **UNVERIFIED — Meta publishes no such number.** Its spam standard is behaviour-based (frequency + repetitiveness + signals), not a quota |
| Ads Manager automated rules limits/thresholds | Set by you in Ads Manager; Meta does not publish a marketing-safe CPA/ROAS — those are your business thresholds |

**Practical cadence (editorial choice, not a platform limit):** 1–2 Page posts/day, Stories as available, group participation a few times a week — always varied, never copy-blasted.

## 6. Ready-to-Use Templates

### Post structures

**Luxury real estate — Page post**
```
[Hook] Sector [X], Gurgaon mein ek aisi inventory jo portals pe list hi nahi hoti.

[Details — 4 short lines] • Configuration: [ ] • Facing/size: [ ] • Possession: [ ] • Price: ₹[ ] (all-inclusive / + charges — sach likho)

[Trust line] RERA no.: [only if verified — warna ye line hata do]

[CTA] Full brochure + actual photos ke liye Messenger mein "BROCHURE" bhejo, ya WhatsApp: +91 86077 45499. Site visits: [days].
```

**Travel — Page post**
```
[Hook] Thailand ₹[X] mein? Haan — agar flights pehle, hotel baad mein book karo.

[Break-up: 3 lines — flights / stay / transfers, honest inclusions]
[CTA] Dates bhejo Messenger mein, exact quote bana dunga. Ya WhatsApp +91 86077 45499.
```

**B2B — Page post (agency/freelance credibility)**
```
[Hook] Ek real-estate client ka CPL 30 din mein [X]% gira — creative change karke nahi, follow-up time 4 ghante se 10 minute karke.
[2–3 lines: how] [CTA] Apne campaigns ka free sanity-check chahiye? Page ko message karo.
```

### Messenger / DM starters (user messages first)

- Instant reply: `Namaste! Pankaj Singh's team se. 🙏 Aap kis baare mein jaanna chahte hain — 1) Property 2) Travel package 3) Ads/marketing help. Number bhejo, main wahi se shuru karta hoon.`
- FAQ auto-answer (price): `[Project] ki current price sheet ye rahi: [link]. Ye prices [month] tak valid hain. Site visit fix karun?`
- Human handoff: `Is sawal ka sahi jawab main personally dunga — team member [time] tak yahi chat mein reply karega. Urgent ho to WhatsApp: +91 86077 45499.`
- Away message: `Abhi hum offline hain (10 AM–7 PM wapas). Message chhod dijiye, pehla reply hamari taraf se hoga — aapko dobara likhne ki zaroorat nahi.`

### Comment reply templates

- Genuine enquiry: `@Name Dhanyavaad! Details Messenger mein bhej diye hain — ek baar check kar lijiye. 🙏`
- "Price please" (public): `@Name Price sheet inbox kar di hai — public mein purani prices confusion karti hain, isliye updated sheet wahi bheji hai.`
- Broker spam / competitor promo on your post: hide comment; no reply.
- Complaint: `@Name Iske liye sorry. Aapka case main personally dekh raha hoon — Messenger mein apna number bhej dijiye, aaj hi call karunga.` (Then actually do it.)
- Praise/testimonial: `@Name Aapke shabdon ke liye dil se shukriya! [Specific detail from their experience] — phir kab mil rahe hain?`

### CTA patterns

- Messenger keyword CTA ("BROCHURE" / "QUOTE" / "VISIT") — pairs with an approved Messenger flow
- Click-to-WhatsApp ad / button: `Chat on WhatsApp: +91 86077 45499`
- Lead Ad with a follow-up promise you keep: "15 minute mein price sheet WhatsApp pe"
- Event/site-visit RSVP via Page event or Messenger — confirmed manually

## 7. Tool Suggestions by Job (no prices — see separate tools guide)

| Job | Tool types / examples |
|---|---|
| Scheduling | Meta Business Suite (native, first choice); Buffer / Hootsuite / Later / Metricool via official API |
| Messenger automation | Business Suite Inbox automations (native); ManyChat or similar Meta-approved Messenger platforms |
| Comment moderation | Business Suite moderation tools + keyword filters (native) |
| Ads automation | Ads Manager automated rules + Advantage tools (native — no third party needed) |
| Lead sync | Business Suite / CRM integrations, Make / Zapier webhooks from Lead Ads |
| Analytics | Business Suite Insights; Ads Manager reporting; official-API dashboards |

## 8. Starter 4-Week Rollout Checklist

**Week 1 — Foundation**
- [ ] Page fully set up in Business Suite; roles audited; 2FA on for all admins
- [ ] Turn on Inbox basics: instant reply, away message, 5 FAQs
- [ ] Set comment keyword moderation + profanity filter
- [ ] Schedule one week of Page posts in Business Suite

**Week 2 — Messenger lead flow**
- [ ] Connect one Meta-approved Messenger platform via Meta login
- [ ] Build one flow: keyword → brochure → qualifying question → human handoff
- [ ] Connect Lead Ads → sheet/CRM sync; test with a dummy lead end-to-end

**Week 3 — Ads automation**
- [ ] Add Ads Manager rules: pause on CPA breach, notify on spend anomaly, scale cautiously on ROAS
- [ ] Daily exception-check habit (5 min) starts
- [ ] One manual, high-value group post per week — no tools, no blasting

**Week 4 — Measure and lock**
- [ ] Review: cost per qualified lead by flow and campaign; kill flows nobody completes
- [ ] Refresh FAQ answers with current prices/offers
- [ ] Document access list + template set; set monthly policy/access re-check reminder
