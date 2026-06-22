# Voics — "Find Your Bottleneck" Pre-Call Workbook

Static web resource sent to every prospect after they book a strategy call. Two jobs: **lift show rate** (the call confirmation is gated behind the diagnosis) and **collect pre-call intel** (we walk into the call already knowing the prospect's bottleneck).

No build step. No backend. Two HTML files. Roughly **10 minutes from this README to live on a Voics subdomain.**

---

## What's in here

```
index.html      — the interactive form (this is what prospects visit)
workbook.html   — the printable workbook (Cmd+P → PDF for the branded 6-page version)
README.md       — this file
```

---

## Live preview

→ **https://oliver899.github.io/find-your-bottleneck/**

Open it, fill it in, hit "Reveal my bottleneck," then "Confirm my call" to see the modal. That's the end-to-end prospect experience.

---

## Just want the files? (no GitHub needed)

If you'd rather not deal with Git, **download both files directly** here:

→ **[https://github.com/oliver899/find-your-bottleneck/archive/refs/heads/main.zip](https://github.com/oliver899/find-your-bottleneck/archive/refs/heads/main.zip)**

That gives you a ZIP with `index.html`, `workbook.html`, and this README. Drop the two HTML files into the web root of whichever subdomain you're using and you're done.

---

## Where this should live — pick a URL

Oliver's working assumption is **one of:**

- `pre-call.voics.co` — descriptive, clear *(most likely)*
- `confirm.voics.co` — matches the call-confirmation framing inside the form
- `bottleneck.voics.co` — branded to the form's headline
- `voics.co/pre-call/` — if you'd rather skip a new subdomain entirely

Whichever you pick, the form expects to live at the root of that URL (so `index.html` is served when prospects hit `/`).

---

## Deploy paths

Three ways, pick the one closest to how you already host. All free.

### Path A — Cloudflare Pages *(recommended, ~10 min)*

Auto-deploys on every `git push`, custom domains, free.

1. Cloudflare → **Workers & Pages → Create → Pages → Connect to Git**.
2. Authorize this repo (`oliver899/find-your-bottleneck`) — or fork it under a Voics GitHub org first.
3. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/`
4. Deploy. You get a `*.pages.dev` URL in ~30s.
5. **Pages → Custom domains** → add the chosen subdomain → follow Cloudflare's DNS instructions.

### Path B — Netlify or Vercel

Same idea — Import from Git → leave build settings blank → deploy → add custom domain. Or drag the ZIP into Netlify Drop for a one-off.

### Path C — Manual upload to whatever Voics already runs

Drop `index.html` and `workbook.html` into the web root of the chosen subdomain. That's it. They're vanilla static HTML, no server runtime needed.

---

## Configuration — required before going live

Four configurable values at the bottom of `index.html`. Search for `// ============== CONFIG ==============` — they're at the top of the `<script>` block.

```js
const VOICS_EMAIL = '';                       // see below
const VOICS_WHATSAPP = '';                    // see below
const WEBHOOK_URL = '';                       // see below — strongly recommended
const SPECIALIST_LABEL = 'success specialist'; // see below
```

### `VOICS_EMAIL` *(leave blank for default behaviour)*

The "Open email to send" button pre-fills a mailto. The TO field is set to whatever this string is.

- **Leave blank:** the prospect's mail client opens with TO empty. The modal already tells them to look up their success specialist's email from their Google Calendar invite (listed as the organiser). Confirmations route directly to the right setter, no shared inbox needed.
- **Set it** to something like `confirm@voics.co` only if there's a routing inbox that auto-distributes confirmations.

### `VOICS_WHATSAPP` *(optional)*

The "Send via WhatsApp" button opens `wa.me/<number>` with the message pre-filled. International format, **no `+`**, no spaces. Example: `14155551234`. If left blank, WhatsApp opens with the message pre-filled but no recipient.

### `WEBHOOK_URL` *(strongly recommended — Slack setup below)*

A POST endpoint where the form silently sends prospect data. Full walkthrough for routing to Slack + Google Sheets is in the next section.

### `SPECIALIST_LABEL`

The role title prospects are emailing. Default `success specialist`. Change to whatever Voics actually calls this role.

---

## Slack notification + Sheet logging setup (Zapier — 10 min)

The form fires two event types:

| Event | When it fires | What you'd want from Slack |
|---|---|---|
| `completed` | Prospect hits "Reveal my bottleneck" — full diagnosis available | "🟢 Sarah Chen completed — bottleneck: SALES (3/9)" |
| `abandoned` | Prospect started filling but left without revealing (3+ fields filled, beacon fires on page unload) | "🟡 Sarah Chen abandoned at Q4 — 6 fields filled. Worth a follow-up." |

Both events POST the same JSON shape (the payload section at the bottom of this doc), just differentiated by the `event` field. Recommended setup:

### Step 1 — Create the Zapier trigger

1. Zapier → Create Zap → Trigger: **Webhooks by Zapier → Catch Hook**.
2. Continue → Zapier gives you a webhook URL like `https://hooks.zapier.com/hooks/catch/12345/abc...`. **Copy it.**
3. Paste that URL into `WEBHOOK_URL` in `index.html` and redeploy.
4. Go back to Zapier → click "Test trigger" → in another tab, open the live form, fill in 3+ fields and reload (or fill it out and reveal). Zapier should catch the payload.

### Step 2 — Add a filter (so completed and abandoned go different places)

For the completed-path Zap:

5. Add step → **Filter by Zapier** → Only continue if `event` (Text) **(Exactly) matches** `completed`.

For abandoned, duplicate the Zap and set the filter to `abandoned`.

### Step 3 — Slack action

6. Add step → **Slack → Send Channel Message**.
7. Pick the channel (e.g. `#voics-bookings`).
8. **Message text** — paste one of these templates:

**For `completed`:**
```
🟢 *New diagnosis completed* — {{name}} ({{business}})
*Bottleneck:* {{bottleneck}}  •  *Revenue:* {{revenue}}
*Scores:* Offer {{scores__0__score}}/9 · Content {{scores__1__score}}/9 · Sales {{scores__2__score}}/9 · Scale {{scores__3__score}}/9
*Biggest block:* {{biggest_block}}
*Wants to walk away knowing:* {{walk_away}}
```

**For `abandoned`:**
```
🟡 *Prospect abandoned* — {{name}} ({{business}})
Filled {{filled_field_count}} fields. Last field: *{{last_field_filled}}*
Revenue: {{revenue}} · Business: {{business}}
Biggest block (if filled): {{biggest_block}}
→ Worth a follow-up DM?
```

### Step 4 — Add a Google Sheet logger (optional but cheap)

9. Add another step → **Google Sheets → Create Spreadsheet Row**.
10. Pick or create a sheet with columns: `timestamp, event, name, business, link, offer_line, revenue, bottleneck, q1, q2, q3, q4, q5, q6, q7, q8, q9, q10, q11, q12, biggest_block, walk_away, filled_field_count, last_field_filled`.
11. Map each column to the corresponding Zapier field.

That's it. Slack ping + sheet row on every event.

### Alternative — Slack incoming webhook direct (no Zapier)

If you'd rather skip Zapier and just hit Slack directly: Slack incoming webhooks expect a specific payload shape (`{ "text": "..." }` or Block Kit), which the form doesn't produce by default. Two options:

1. **Easier:** use Zapier or Make as the middleman (above).
2. **Custom:** write a tiny serverless function (Cloudflare Worker / AWS Lambda) that receives the form's JSON, formats it for Slack, and forwards. ~30 lines of code. Happy to provide a starter if you want this route.

### Don't want Slack at all?

Set `WEBHOOK_URL` to any endpoint you want — internal API, HubSpot inbound, Make.com scenario, anything that accepts POST + JSON. The payload shape is documented at the bottom of this doc.

---

## How to test before going live (5 min)

1. Open the deployed URL.
2. Scroll through the form — confirm fonts load, colours look right, the four lever sections render with italic serif numerals.
3. Fill in just name + business + one radio answer, then **close the tab without revealing.** Within a few seconds, you should see an `event: abandoned` payload arrive at the webhook (Slack, sheet, wherever).
4. Re-open the form, fill it fully, click **"Reveal my bottleneck →"** — diagnosis panel reveals. A second payload should arrive with `event: completed`.
5. Click **"Confirm my call →"** — modal opens, three channel buttons (Email / WhatsApp / Copy), escape link at the bottom.
6. Click **Email** — mailto opens with subject `CALL CONFIRMATION — ...` and body containing all answers + diagnosis.
7. Click **Copy answers** — paste anywhere to verify the formatted summary is on the clipboard.
8. Visit `/workbook.html` — confirm the 6-page printable renders. Cmd+P → Save as PDF should produce a clean A4 PDF.

If any of those fail, ping Oliver.

---

## Webhook payload reference

### `completed` event

```json
{
  "event": "completed",
  "submitted_at": "2026-06-22T14:31:00.000Z",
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
    { "key": "offer",   "label": "Offer",   "score": 7 },
    { "key": "content", "label": "Content", "score": 4 },
    { "key": "sales",   "label": "Sales",   "score": 3 },
    { "key": "scale",   "label": "Scale",   "score": 5 }
  ]
}
```

### `abandoned` event

```json
{
  "event": "abandoned",
  "abandoned_at": "2026-06-22T14:28:00.000Z",
  "filled_field_count": 6,
  "last_field_filled": "q4",
  "name": "Sarah Chen",
  "business": "Agency Growth Co",
  "offer_line": "We help SaaS founders scale to $1M ARR through content",
  "revenue": "$15K–$50K",
  "q1": "2", "q2": "2", "q3": "3",
  "q4": "1"
}
```

Lever scores are out of 9. Lowest = bottleneck. Tiebreaker: Offer → Content → Sales → Scale (upstream wins).

---

## Updating the form later

After deploy, content updates happen by editing `index.html` (or `workbook.html`) and either pushing to `main` (Git-connected hosts auto-redeploy) or re-uploading manually.

Common tweaks:

- **Question wording** — search `class="q-text"` (form) or `class="q"` (workbook).
- **Diagnosis copy** — search `const DIAGNOSES` near the bottom of `index.html`. Each lever has `heading`, `signal`, `misdiag`, `work` strings.
- **Success specialist label** — `SPECIALIST_LABEL` constant.
- **Brand colours** — CSS variables at the top of each file (`--wine`, `--pink`, etc.).

---

## Things worth flagging

- **Google Fonts CDN dependency.** `Cormorant Garamond` + `Inter` load from `fonts.googleapis.com`. If Voics blocks external CDNs, fonts fall back to system serif/sans — still readable, loses the editorial feel. Self-host them if you need to.
- **Abandonment beacon uses `navigator.sendBeacon`.** Supported by every modern browser. On very old browsers it silently no-ops — no error, just no abandonment notification.
- **No backend.** Scoring + scoring logic all client-side. The webhook is fire-and-forget; if it fails, the prospect still sees their diagnosis. Failure mode = silently missing data, not a broken UX.
- **No analytics / tracking.** No GA, no pixels. If Voics wants per-page tracking, easy add — say the word.
- **Mobile-first.** Designed mobile-first since post-booking links open on phones. Worth eyeballing on iOS Safari + Android Chrome before going live.
- **`noindex` is set** on both files — they won't surface in Google. If you want the form indexable in production, remove the `<meta name="robots" content="noindex,nofollow">` line from both HTML files.

---

## Contact

- **Briefer:** Oliver Thomson — Head of Sales, Voics (`oliver@compoundautomations.com`)
- **Live preview:** `https://oliver899.github.io/find-your-bottleneck/`
- **Repo:** `https://github.com/oliver899/find-your-bottleneck`
- **Direct download (no GitHub):** `https://github.com/oliver899/find-your-bottleneck/archive/refs/heads/main.zip`

Want this repo transferred under a Voics GitHub org? Easy — GitHub has a one-click transfer flow. Ping Oliver.
