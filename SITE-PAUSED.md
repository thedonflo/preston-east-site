# Site paused — temporary redirect (since 2026-11-28)

**Status:** PAUSED. Every URL on `prestoneastsolutions.com` (and `www.`) returns a
**307 Temporary Redirect** to **https://prestonsolutionsllc.com/** (the Preston
home-improvement business, sibling repo `../Preston_Home_Improvement`).

**Why:** Owner is focusing on the home-improvement business and doesn't want the
IT-consulting site competing with it (search results, brand confusion, leads landing
in the shared GHL account). It's a pause, not a shutdown. The site may come back.

**Why 307, not 301:** a 307 is temporary. Browsers don't cache it permanently, and
search engines keep this domain's index and ranking instead of moving them to the
destination. Don't change this to a 301 unless the owner decides the IT site is
gone for good. A 301 is hard to undo because browsers and Google remember it.

## What it does

| Request | Result |
|---|---|
| Any path, e.g. `/`, `/services`, `/pricing`, `/robots.txt` | `307` → `https://prestonsolutionsllc.com/` (path dropped on purpose: the old paths don't exist on the new site) |
| `POST /api/contact` | also redirected, so the contact form and GHL chat widget can't create new leads |

`www.prestoneastsolutions.com/*` first hits Vercel's domain-level `308 → apex`
(set up at the 2026-06-20 DNS cutover, separate from this pause), then the 307 above.
Leave it. It only canonicalizes www to the bare domain.

All site code is still in the repo, unchanged. Only the redirect sits on top.

**Verified live 2026-11-28** (commit `e7e580a`): `/`, `/services`, `/pricing`,
`/robots.txt` → `307 location: https://prestonsolutionsllc.com/`; `POST /api/contact` → 307;
following the redirect lands on `200 https://prestonsolutionsllc.com/`.

## Where it lives now (Vercel)

- File: `site/vercel.json` → `redirects` rule `"/(.*)"` with `"permanent": false` (= 307).
- Vercel project root directory is `site/`, so that's where Vercel reads `vercel.json`.
- Deploys automatically on push to `main` of `github.com/thedonflo/preston-east-site`.

## How to un-pause

1. Delete `site/vercel.json` (or revert the commit that added it: `git log -- site/vercel.json`).
2. Delete or update this file.
3. Push to `main`. The full site is back once the deploy finishes. Verify with
   `curl -sI https://prestoneastsolutions.com/` → expect `200`, not `307`.
4. Check the GHL side still works (contact form → GHL contact, chat widget).

## Moving off Vercel while still paused

The redirect is a hosting rule, not app code, so a new host needs the equivalent rule.
The rule: **every path, any method → 307 → `https://prestonsolutionsllc.com/`.**

**Netlify** (`_redirects` in publish dir):
```
/*  https://prestonsolutionsllc.com/  307!
```

**Cloudflare Pages** (`_redirects`):
```
/*  https://prestonsolutionsllc.com/  307
```
Or skip hosting entirely: a Cloudflare **Redirect Rule** on the zone
(all incoming requests → static URL, status 307).

**nginx:**
```nginx
server {
    server_name prestoneastsolutions.com www.prestoneastsolutions.com;
    return 307 https://prestonsolutionsllc.com/;
}
```

**Apache** (`.htaccess`):
```apache
RedirectMatch 307 ^/.*$ https://prestonsolutionsllc.com/
```

**Registrar / DNS forwarding** (GoDaddy, Namecheap, etc.): set domain forwarding to
`https://prestonsolutionsllc.com/` and choose **temporary (302/307)**, not permanent (301).
No hosting is needed for this. It's the simplest option if the site stays paused long-term.

When moving hosts, remove `site/vercel.json`. The other host ignores it, but it'll
mislead whoever reads the repo next.

## Moving to a new host and un-pausing at the same time

Build the Astro site in `site/` (`npm ci && npm run build`) and deploy it without any
redirect rule. Note: `site/astro.config.mjs` uses the `@astrojs/vercel` adapter (needed
for the server-rendered `/api/contact` route). On another host, swap it for that host's
Astro adapter (`@astrojs/netlify`, `@astrojs/cloudflare`, `@astrojs/node`).
