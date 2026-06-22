# Voics — "Find Your Bottleneck" Pre-Call Workbook

Static web resource sent to every prospect after they book a strategy call. Two jobs: **lift show rate** (the call confirmation is gated behind the diagnosis) and **collect pre-call intel** (we walk into the call already knowing the prospect's bottleneck).

This repo contains everything needed to deploy. No build step, no dependencies, no backend required.

---

## What's in this repo

```
index.html      — the interactive form (this is the URL prospects will visit)
workbook.html   — the printable workbook (Cmd+P → Save as PDF for a 6-page branded PDF)
README.md       — this file
```

Two HTML files. That's it. They use Google Fonts via CDN; everything else is inline.

---

## Live preview

While you're reviewing or setting this up, the staging copy is at:

→ **https://oliver899.github.io/find-your-bottleneck/**

(GitHub Pages, `noindex` on both files so it won't surface in search.)

---

## Quick start — Cloudflare Pages (recommended, ~10 min)

This is the cleanest path because Cloudflare Pages auto-deploys on every `git push`, supports custom domains natively, and is free.

1. Sign into Cloudflare → **Workers & Pages → Create → Pages → Connect to Git**.
2. Authorize Cloudflare to read this repo (`oliver899/find-your-bottleneck`) — or fork it into the Voics org first if you'd rather have it under the team.
3. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/`
4. Click **Save and Deploy**. You'll get a `*.pages.dev` URL within ~30s.
5. **Pages → Custom domains → Set up a custom domain.** Add the chosen subdomain (see "URL" below) and follow Cloudflare's DNS instructions.

That's it. Future updates: push to `main`, Cloudflare redeploys automatically.

---

## Alternative deploys

### Netlify

`netlify.com` → Add new site → Import from Git → pick this repo → Build settings: leave blank → Deploy. Add custom domain in Site settings → Domain management.

### Vercel

`vercel.com` → Add New → Project → Import → pick this repo → Framework: Other → Deploy. Custom domain in Project Settings → Domains.

### Manual upload (any host)

Drop `index.html` and `workbook.html` into the web root of whichever subdomain is being used. That's it. No build, no server-side rendering.

### Embed in existing site

If you'd rather host this as a page on the existing `voics.co` site rather than a subdomain, drop both files into a `/pre-call/` directory under the existing site root. Prospects would visit `voics.co/pre-call/`.

---

## URL — where this should live

**Oliver will confirm the exact subdomain with you**, but the working assumption is one of:

- `pre-call.voics.co` *(most likely — descriptive and clear)*
- `confirm.voics.co` *(matches the call-confirmation framing inside the form)*
- `bottleneck.voics.co` *(branded to the form's headline)*
- `voics.co/pre-call/` *(if you'd rather avoid a new subdomain)*

Whichever you go with, the form expects to live at the root of that URL (so `index.html` is served when prospects hit `/`).

---

## Configuration — required before going live

There are four configurable values at the bottom of `index.html`. Search for `// ============== CONFIG ==============` — they're at the top of the `<script>` block.

```js
const VOICS_EMAIL = '';                       // see below
const VOICS_WHATSAPP = '';                    // see below
const WEBHOOK_URL = '';                       // see below
const SPECIALIST_LABEL = 'success specialist'; // see below
```

### `VOICS_EMAIL` *(optional — leave blank for default behaviour)*

The "Open email to send" button inside the confirmation modal pre-fills a mailto with subject + body. The recipient (TO field) is set to whatever this string is.

- **Leave blank (recommended for now):** the prospect's mail client opens with TO empty. The modal explicitly tells them to look up their success specialist's email from their Google Calendar invite. This keeps each confirmation routed to the right setter directly, without needing a shared inbox.
- **Set it** to something like `confirm@voics.co` only if there's a routing inbox that auto-distributes confirmations to the right setter on the team.

### `VOICS_WHATSAPP` *(optional)*

The "Send via WhatsApp" button opens `wa.me/<number>` with the message pre-filled. International format, **no `+`**, no spaces. Example: `14155551234`. If left blank, WhatsApp opens with the message pre-filled but no recipient — prospect chooses who to send it to.

Talk to Oliver about whether there's a Voics team WhatsApp number this should default to.

### `WEBHOOK_URL` *(strongly recommended)*

A POST endpoint where the form silently submits the prospect's full answers + computed diagnosis the moment they hit "Reveal my bottleneck." Cleanest options:

- **Zapier "Catch Hook"** → routes to Slack, a Google Sheet, HubSpot, etc.
- **Make.com webhook** → same idea
- **A Voics-internal endpoint** if you have one

The payload structure is at the bottom of this doc. If this is wired up, the team gets every submission automatically in Slack/CRM the moment a prospect reveals their diagnosis. The "Confirm my call" modal then becomes just an accountability layer on top of data you already have.

### `SPECIALIST_LABEL`

What we call the person prospects are emailing. Default is `success specialist`. Change to `client lead`, `call concierge`, or whatever the actual title is at Voics. Used in the confirmation modal copy.

---

## How to test before going live (5 min)

1. Open the deployed URL.
2. Scroll through the form — confirm fonts load, colours look right, the four lever sections render with italic serif numerals.
3. Fill in a few questions (use ticks across the lowest-scoring options for one lever to trigger that bottleneck).
4. Click **"Reveal my bottleneck →"** — confirm the diagnosis panel reveals with the right lever, score breakdown, and the per-bottleneck copy.
5. Click **"Confirm my call →"** — confirm the modal opens with backdrop blur, three channel buttons (Email / WhatsApp / Copy), and an "Already confirmed" escape at the bottom.
6. Click **Email** — confirm a mailto opens with subject pre-filled (`CALL CONFIRMATION — ...`) and body containing all answers + diagnosis.
7. Click **Copy answers** — paste anywhere to verify the formatted summary is on the clipboard.
8. Click **Send via WhatsApp** — confirm WhatsApp opens with the message pre-filled.
9. Visit `/workbook.html` — confirm the 6-page printable renders. Cmd+P → Save as PDF should produce a clean A4 PDF.

If any of those fail, ping Oliver and we'll fix.

---

## Webhook payload (for the recipient endpoint)

If `WEBHOOK_URL` is set, the form POSTs JSON with this shape on every reveal:

```json
{
  "name": "Sarah Chen",
  "business": "Agency Growth Co",
  "link": "instagram.com/sarahchen",
  "offer_line": "We help SaaS founders scale to $1M ARR through content",
  "revenue": "$15K–$50K",
  "q1": "2", "q2": "2", "q3": "3",
  "q4": "1", "q5": "1", "q6": "2",
  "q7": "1", "q8": "1", "q9": "1",
  "q10": "2", "q11": "1", "q12": "2",
  "biggest_block": "Can't get a steady flow of qualified calls",
  "walk_away": "A clear next 90 days",
  "bottleneck": "sales",
  "scores": [
    { "key": "offer", "label": "Offer", "score": 7 },
    { "key": "content", "label": "Content", "score": 4 },
    { "key": "sales", "label": "Sales", "score": 3 },
    { "key": "scale", "label": "Scale", "score": 5 }
  ]
}
```

Lever scores are out of 9. Lowest score = the bottleneck. Tiebreaker: Offer → Content → Sales → Scale (upstream wins).

---

## Updating the form later

Once deployed, content updates happen by editing `index.html` (or `workbook.html`) and pushing to `main`. Cloudflare/Netlify/Vercel auto-redeploy on push. Manual deployments just re-upload the changed files.

Common updates you'll want to handle without coming back to Oliver:

- **Tweaking question wording** — search for `class="q-text"` (in `index.html`) or `class="q"` (in `workbook.html`).
- **Adjusting diagnosis copy** — search for `const DIAGNOSES` near the bottom of `index.html`. Each lever has `heading`, `signal`, `misdiag`, `work` strings.
- **Changing the success-specialist label** — `SPECIALIST_LABEL` constant.

---

## Anything load-bearing to know

- **Google Fonts CDN dependency.** `Cormorant Garamond` (serif) and `Inter` (sans) load from `fonts.googleapis.com`. If Voics blocks external CDNs, the fonts will fall back to system serif + sans — still readable but loses the editorial feel. If that's a concern, self-host the fonts.
- **No backend.** All scoring runs in the browser. The webhook is fire-and-forget; if it fails (network error, endpoint down), the prospect still sees their diagnosis. They just won't show up in your CRM until the webhook is fixed.
- **No tracking.** No GA, no pixels. If Voics wants tracking on this page (form opens, fills, reveals, modal opens), it's an easy add — just say the word.
- **Mobile-first.** Most post-booking links get opened on mobile. The form is designed for that — but worth eyeballing on iOS Safari + Android Chrome before going live.

---

## Contact

- **Briefer:** Oliver Thomson — Head of Sales, Voics (`oliver@compoundautomations.com`)
- **Live preview:** `https://oliver899.github.io/find-your-bottleneck/`
- **Repo:** `https://github.com/oliver899/find-your-bottleneck`

If you'd rather have this repo transferred to a Voics GitHub org, easy to do via GitHub's transfer flow — ping Oliver.
