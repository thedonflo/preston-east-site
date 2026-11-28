# Preston East Solutions: Website

Marketing site for **Preston East Solutions**, an IT consultancy serving small
businesses (1–50 employees). Tagline: *"Enterprise-grade IT without a CTO."*

> ## ⏸️ Current status: PAUSED (since 2026-11-28)
>
> Every URL on **prestoneastsolutions.com** returns a **307 Temporary Redirect** to
> **https://prestonsolutionsllc.com/**, the owner's home-improvement business. All site
> code is intact; only a redirect rule sits on top.
>
> **To un-pause:** delete `site/vercel.json` and push to `main`.
> Full details, the reasoning, and how to recreate the redirect on another host are in
> [`SITE-PAUSED.md`](SITE-PAUSED.md).

---

## At a glance

| | |
|---|---|
| **Domain** | `prestoneastsolutions.com` (`www` → apex) |
| **Stack** | Astro 5 + Tailwind CSS 3 + TypeScript (strict) |
| **Hosting** | Vercel, auto-deploys on push to `main` |
| **Runtime** | Node 24.x. Static pages, plus one server function, `/api/contact` |
| **Backend / CRM** | GoHighLevel (GHL): contacts, booking calendars, email/SMS workflows, AI chat widget |
| **DNS registrar** | Bluehost |
| **Email** | Titan mailbox (`info@`) for receiving; GHL sends from the subdomain `mg.prestoneastsolutions.com` |
| **Live since** | 2026-06-20 · **Paused** 2026-11-28 |

## Repository layout

```
site/                     Astro project (the actual website)
  astro.config.mjs        Vercel adapter, sitemap, Tailwind; Vite polling for WSL
  vercel.json             ⏸️ the pause redirect (delete to un-pause)
  src/pages/              10 routes + api/contact.ts
  src/components/         ~23 section components (Hero, PricingTiers, FAQ, …)
  public/                 favicon, robots.txt
SITE-PAUSED.md            pause record + un-pause and migration instructions
site-content-and-build-guide.md   content source of truth + visual identity spec
hybrid-build-plan.md      planning brief for the Astro + GHL architecture (historical)
it-health-check-*         lead-magnet template, sample, and rendered PDF
phase3-paste-manifest.md  retired GHL-template work (historical)
```

### Pages

`/` (13-section home) · `/services` · `/pricing` · `/about` · `/contact` ·
`/health-check` (free IT Health Check intake + booking) · `/scoping-call` (booking) ·
`/privacy` · `/terms` · `/sms-policy`

### Running locally

```bash
cd site
npm ci
npm run dev       # http://localhost:4321
npm run build     # production build
npm run check     # type check
```

`/api/contact` needs two environment variables (set in Vercel; never commit them):
`GHL_API_KEY` and `GHL_LOCATION_ID`. Without them the endpoint returns a
user-safe error.

### Visual identity

Dark background (`#0E0E0E`), "Preston Lime" accent (`#C5F82A`), Lora serif
headlines with italic lime emphasis, Inter for body text, tracked all-caps labels.
Full spec in `site-content-and-build-guide.md` §6.

---

## History

### Phase 0: Strategy (2026-06-03)

The owner's existing IT site lived at `prestonsolutionsllc.com` on FastFunnels. The goal
was a stronger site with clear offerings, transparent pricing, and lead capture.
Decisions locked:

- Keep the IT-services focus and borrow the page anatomy of a reference agency site.
- New domain `prestoneastsolutions.com`; ideal customer is an SMB with 1–50 employees.
- Six services, three pricing tiers plus Custom, and a **free IT Health Check** as the
  lead magnet.
- AI services held back (only a soft "coming 2026" mention).

The IT Health Check one-pager template and a rendered sample PDF were drafted the same week.

### Phase 1: First attempt on a GHL template (2026-06-04, abandoned)

The domain was pointed at GoHighLevel's website builder and a stock "IT Advisor"
template was published and partly rebranded. Within a session it was clear the
template couldn't reach the intended dark + lime + serif look.

### Phase 2: Pivot to a hybrid build (2026-06-04)

**Decision:** build the marketing site in code (Astro + Tailwind on Vercel) and keep
GHL as the operations backend (CRM, calendars, workflows, chat). The content and
design spec carried over; only the template work was retired.

The full site was built in about a day: shared layout and nav, all 13 home-page sections,
and every sub-page. Copy was reworked along the way to read less like a résumé, with
credentials reframed as "capabilities" and a less personal founder story.

### Phase 3: Deploy and wire up GHL (2026-06-05 → 06-06)

- Moved the site out of the parent monorepo into its own repo and deployed it to Vercel
  through the dashboard import (the Vercel CLI was unreliable from WSL).
- Built `/api/contact`, a server function that creates or updates the GHL contact,
  tags it by form source, and attaches a note with the submission details.
- Created two GHL booking calendars (IT Health Check, Scoping Call) through the API and
  embedded them. They had to be recreated with notification settings, because the
  first version sent no confirmation emails.
- Built two GHL automation workflows: **Health Check Confirmation** (emails plus SMS
  reminders 24h and 1h before the appointment) and **Contact Form Nurture**.
- Ran a link and accessibility audit: 0 broken links, and one ARIA fix shipped.

### Phase 4: SMS compliance (2026-06-07 → 06-15)

US business texting requires **A2P 10DLC** carrier registration.

- Added SMS consent capture to the phone-collecting forms and a TCR-compliant
  `/sms-policy` page.
- Embedded the GHL chat widget, kept off pages that collect phone numbers per GHL's
  Quick-setup compliance rule.
- The A2P campaign was **approved 2026-06-11**.
- Found and fixed a workflow bug: the SMS wait step counted 24h from booking instead of
  24h *before* the appointment. Both SMS reminders were then verified on a real handset.
- Switched `/api/contact` from create to **upsert** so repeat submissions don't fail
  on duplicate phone numbers.

### Phase 5: Pre-launch polish (2026-06-15 → 06-19)

- Added a sitemap and `robots.txt`. Enabled Vercel Web Analytics.
- Lighthouse mobile pass, then fixed render-blocking resources and layout shift on the
  three pages that scored below 80.
- Fixed a headline rendering bug for mid-title emphasis.
- Trained the GHL **Conversation AI** chat bot on a 78-question knowledge pack.
  It passed 12 of 12 routing tests with no invented answers.
- Set up email: a Titan mailbox for receiving, `hello@` forwarding to `info@`, and a
  dedicated GHL sending subdomain (`mg.`) so SPF, DKIM and DMARC never conflict with the
  root domain's mail records.

### Phase 6: Launch (2026-06-20)

**DNS cutover:** TTL lowered in advance, then the apex `A` record and the `www` CNAME
were moved from GHL to Vercel. Valid HTTPS + HSTS, `www` → apex, and all email records
confirmed intact. The old GHL site was detached from the domain.

Same day: site copy repositioned from a solo-operator voice to a team voice, and federal
experience restated without subcontract framing (FAQ follow-up 2026-06-21). The chat
bot's knowledge pack was refreshed to match.

### Phase 7: Maintenance (2026-09-26)

Vercel retired Node 20 on 2026-10-01, so the site was upgraded ahead of time:
**Astro 4.16 → 5.18**, `@astrojs/vercel` 7 → 9, `output: 'hybrid'` → `'static'`
(the contact route stays server-rendered), Node 20 → **24**. Build output was verified
identical to the old version.

Around the same time the owner started a separate **home-improvement business site**
for `prestonsolutionsllc.com`, in its own repository.

### Phase 8: Paused (2026-11-28)

To keep focus on the home-improvement business and avoid the two sites competing
(search results, brand confusion, leads mixing in the shared GHL account), every route
now **307-redirects to `https://prestonsolutionsllc.com/`**.

- **307 (temporary), not 301 (permanent):** browsers don't cache it permanently and
  search engines keep this domain's index, so the pause can be reversed cleanly.
- The contact endpoint and chat widget are unreachable while paused.
- See [`SITE-PAUSED.md`](SITE-PAUSED.md) for how to undo it and for equivalents on
  Netlify, Cloudflare, nginx, Apache, and registrar forwarding.

---

## Lessons worth keeping

- **WSL + Windows-mounted drives:** Vite's file watcher misses edits, so
  `vite.server.watch.usePolling: true` stays in `astro.config.mjs`.
- **Vercel adapter ↔ Node version must match.** An adapter that doesn't recognise the
  build's Node version silently emits a retired runtime, and the deploy fails.
- **GHL's admin UIs** (calendars, automations, Trust Center) are cross-origin iframes and
  can't be reliably automated. Use the GHL API, or write paste-ready specs for a human.
- **GHL workflow waits:** use "until scheduled date/time, before appointment", not
  a fixed "wait 24 hours" step.
- **A2P 10DLC:** a phone number must exist before A2P registration matters. Quick setup
  (chat-widget opt-in) is easier to pass than Manual setup. Never put the chat widget
  on a page that also has a phone-collecting form.
- **Mail DNS:** a dedicated sending subdomain avoids merging SPF records.
- **Vercel preview deploys** sit behind Vercel login, so verify redirects and routing on
  production with `curl`.

## Related

- Home-improvement site (the redirect target): separate repository,
  `Preston_Home_Improvement`.
