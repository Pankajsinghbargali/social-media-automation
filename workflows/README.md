# Social Media Automation — n8n Workflows

Original, import-ready n8n workflows for Pankaj Singh's social media work
(Instagram, Facebook, LinkedIn, YouTube — performance marketing, luxury real
estate / travel / B2B, India NCR).

**No real keys, tokens, or passwords are stored in any of these files.**
Every credential is an empty placeholder reference. You connect your own
accounts inside n8n after import (see each workflow below). Anything that
says `REPLACE_WITH_...` in a node is a value you fill in yourself — your
Page ID, Instagram user ID, channel ID, sheet link, or your own email.

> Related: For broader n8n and marketing automation beyond social media, see [automations-for-marketers](https://github.com/Pankajsinghbargali/automations-for-marketers).

## Files

| File | Workflow |
|---|---|
| `a-content-calendar-autopost.json` | A — Content Calendar Autopost |
| `b-youtube-to-shorts-posts.json` | B — New YouTube Video → Cross-Platform Posts + Shorts Task |
| `c-dm-comment-triage.json` | C — DM / Comment Triage (human approval — no auto-send to leads) |
| `d-weekly-analytics-digest.json` | D — Weekly Analytics Digest |
| `e-repurposing-chain.json` | E — Long Video Repurposing Chain |

---

## How to import any workflow (same steps for all five)

1. Open your n8n instance (self-hosted or n8n Cloud) and sign in.
2. Click **Add workflow** (top right) → **Import from File** (in the `⋯` menu),
   or press `Ctrl+O` in the workflow editor and choose the `.json` file.
3. The workflow opens **inactive**. Do not activate it yet.
4. Click each node that shows a credential warning and connect your own
   account (n8n → **Credentials** → **New**). Credential names needed per
   workflow are listed below — names only, you supply the actual values in
   n8n's own credential screens, never in the JSON.
5. Replace every `REPLACE_WITH_...` placeholder (IDs, sheet links, email)
   and paste your Google Sheet URL/ID into each Google Sheets node.
6. Click **Test workflow / Execute Workflow** once with test data and check
   every node's output before going live.
7. Only then toggle the workflow **Active** (top right).

Tip: import and test in this order — **A**, then **B**, then **E**, then
**D**, then **C** (C has the most platform-permission caveats).

---

## A — Content Calendar Autopost (`a-content-calendar-autopost.json`)

**What it does:** Every 30 minutes it reads a Google Sheets content calendar,
keeps only rows where `Status = Ready` and `Scheduled_For` is due, and posts
each row to Instagram, Facebook, or LinkedIn (one sheet row per platform),
then writes `Status = Posted` + the post time back to the sheet.

**Sheet columns needed:** `Platform`, `Caption`, `Media_URL`,
`Scheduled_For` (ISO date-time), `Status`, `Posted_At`.
`Media_URL` must be a publicly reachable image/video URL — the platforms
fetch it themselves.

**Credentials needed (names only):**
- Google Sheets account (OAuth2 — your Google account)
- Meta Graph API access token (used by the Instagram and Facebook nodes)
- LinkedIn OAuth2 access token

**Caveats:**
- Instagram publishing needs an **Instagram Business or Creator account
  linked to a Facebook Page**, and it is a **two-step** process (create media
  container → publish). The workflow includes step 1; add the
  `/media_publish` HTTP node after connecting your token. Reels/video have
  extra container-status polling — test with a photo first.
- Your Meta app needs the relevant publishing/insights permissions, and for
  use beyond your own accounts/pages it must pass **Meta App Review**.
  Long-lived Page tokens are recommended; short user tokens expire (~60 days
  max even when extended).
- LinkedIn: personal-profile posting needs the `w_member_social` scope.
  **Company Page posting is not self-serve** — it needs LinkedIn's Community
  Management API approval. Image posts also need LinkedIn's Assets API
  upload step first (noted in the node).

## B — New YouTube Video → Posts + Shorts Task (`b-youtube-to-shorts-posts.json`)

**What it does:** Polls your YouTube channel's RSS feed every 30 minutes.
On a new video it drafts announcement copy, posts it to your Facebook Page
and LinkedIn, adds a **Shorts clipping task row** to a Google Sheet
(including the Instagram caption draft, since Instagram posts can't carry a
clickable link), and emails you a summary.

**Credentials needed (names only):**
- Meta Graph API access token (Facebook post)
- LinkedIn OAuth2 access token
- Google Sheets account (OAuth2 — your Google account)
- Google account for Gmail (to send the summary email)

**Caveats:**
- The RSS trigger needs **no YouTube API key and uses no quota** — you only
  need your channel ID (in the feed URL). If you want richer data (duration,
  tags), swap in the YouTube node with a Google/YouTube OAuth credential;
  the YouTube Data API has a daily quota (default 10,000 units).
- Same Meta App Review and LinkedIn approval caveats as Workflow A.
- RSS polling can re-fire on feed changes in some setups — check the sheet
  after the first day and add a "already announced" check if you see doubles.

## C — DM / Comment Triage (`c-dm-comment-triage.json`)

**What it does:** Every 15 minutes it pulls recent Facebook Page comments via
the Meta Graph API, classifies each one with simple keyword rules —
**lead / question / spam / other** (word lists are in the Code node; edit
them to your business) — and drafts a reply for each. Routing:
- **Lead** → saved to a Leads sheet + email alert to you.
- **Question / Other** → logged to a sheet with the draft, for manual review.
- **Spam** → flagged only. Never replied to.

**Approval step (important):** Lead replies are **never auto-sent**. After a
lead is saved and alerted, the flow **pauses at a human approval gate**. The
"send reply" HTTP node can only run for an item a human has marked
`Approved = YES`. Review/edit the draft in the sheet first. Do not wire the
Classify or Lead nodes directly into the send node.

**Credentials needed (names only):**
- Meta Graph API access token
- Google Sheets account (OAuth2 — your Google account)
- Google account for Gmail (lead alerts)

**Caveats:**
- This polling version covers **public Page comments**. True **DMs**
  (Messenger / Instagram messaging) require a live Meta app with a
  **webhook subscription** and **App Review for messaging permissions**
  (`pages_messaging` / Instagram messaging permissions) — the node notes in
  the workflow explain where a Webhook trigger would plug in.
- Add de-duplication (store processed comment IDs) before running it
  unattended long-term, so older comments are not re-processed every cycle.
- Keyword classification is deliberately simple — expect some false
  positives/negatives; that is exactly why the approval gate exists.

## D — Weekly Analytics Digest (`d-weekly-analytics-digest.json`)

**What it does:** Every **Monday at 09:00** it pulls basic stats — Instagram
insights and Facebook Page insights (Meta Graph API) and YouTube channel
statistics (YouTube node) — merges them, builds one digest row, appends it
to a Google Sheet, and emails you a short summary.

**Credentials needed (names only):**
- Meta Graph API access token (Instagram + Facebook insights)
- Google account for YouTube (YouTube OAuth2 credential)
- Google Sheets account (OAuth2 — your Google account)
- Google account for Gmail (digest email)

**Caveats:**
- Meta metric names/availability change between Graph API versions, and
  insights return arrays — **run it once manually and check the Compile
  (Code) node**; if a Facebook field lands blank, map it there. That is
  expected first-run tuning, not a broken workflow.
- **LinkedIn is intentionally not included:** personal-profile analytics are
  not available via a public API, and Company Page analytics require
  LinkedIn partner / Community Management API approval.
- YouTube **Analytics** (watch time, per-video retention) is a separate API
  from the channel statistics used here and needs its own access.

## E — Long Video Repurposing Chain (`e-repurposing-chain.json`)

**What it does:** Every 2 hours it reads a "Repurposing Queue" Google Sheet.
For each row with `Status = New` it creates **3 clip tasks** (hook clip,
main-tip clip, conclusion/CTA clip — all specified as vertical 9:16 with
burned-in captions), sends the title/topic to an AI step that **drafts** a
hook + caption + hashtags, writes tasks and draft back to the same sheet
row with `Status = Needs Review`, and emails you that it's ready.

**Sheet columns needed:** `Video_URL`, `Title`, `Topic`, `Status`,
`Clip_1_Task`, `Clip_2_Task`, `Clip_3_Task`, `Caption_Draft`, `Hook_Draft`.

**Credentials needed (names only):**
- Google Sheets account (OAuth2 — your Google account)
- AI provider API key (the placeholder HTTP node targets an OpenAI-style
  chat completions endpoint — or swap in n8n's OpenAI/LangChain node with
  your own provider credential)
- Google account for Gmail (review notification)

**Caveats:**
- **n8n does not cut video.** The clip outputs are editing tasks for you, an
  editor, or a separate clipping/transcription service. To automate cutting,
  insert an HTTP Request node calling that service where the workflow notes
  indicate, and store the returned clip URLs in the sheet.
- The AI step **only drafts** — nothing is posted from this workflow. After
  human review, schedule finished clips through **Workflow A**.
- Set a real model name in the AI node when you connect your key; AI usage
  is billed by your own provider account.

---

## General platform notes (all workflows)

- **Meta (Instagram/Facebook):** a Meta developer app is required; permissions
  used on accounts you don't own/admin need App Review and possibly Business
  Verification. Keep tokens in n8n Credentials — never paste them into node
  JSON bodies (the empty `access_token` fields in these files are
  placeholders for the credential-based auth).
- **LinkedIn:** API access is the most restricted of the four — plan for the
  approval timelines above, especially for Company Pages.
- **YouTube:** RSS = no key/no quota; Data API = OAuth + daily quota;
  Analytics API = separate approval surface.
- **Google Sheets/Gmail:** standard Google OAuth sign-in inside n8n; if you
  self-host n8n with your own Google Cloud project, the OAuth consent screen
  may need to be published or your account added as a test user.
- Test every workflow manually once, with one real row/post, before
  activating its schedule.
