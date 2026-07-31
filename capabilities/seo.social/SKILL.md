---
id: seo.social
kind: capability
name: seo-social-cards
description: Audit and generate Open Graph and Twitter/X social-card tags for a page — check og:title/description/url/type, og:image presence/size/reachability, and twitter:card/title/description/image, then inject complete card tags inferred from the page.
requiresTools: []
requiresIntegrations: []
source: https://github.com/Hainrixz/claude-seo-ai/tree/main/skills/seo-social-cards
author: Hainrixz
imported: 2026-07-24
---

<!-- Adapted for Cortex from the upstream skill named in `source:` above. Licence and attribution: see NOTICE. -->

# SEO — social cards (Open Graph and Twitter/X)

Social cards control how a URL renders when shared on social, chat, and AI assistants — a CTR/sharing signal, not a ranking one (see Honesty). Open Graph tags live in the same `<head>`-level hygiene tier as canonical URLs and structured data, so audit them together.

## Get the page

Before auditing, obtain the page's markup once and work from that snapshot:

- **A live URL:** fetch it and keep the HTML. If the site is client-rendered and the `<head>` is populated by JavaScript, say so and audit the rendered markup if you can obtain it; if you cannot, report the audit as **blocked**, never as a pass.
- **A local repo:** read the file that actually emits the `<head>` (template, layout component, or static HTML) rather than the built output, since that is where the fix has to land.

Record which of the two you used — every finding below is only as good as its snapshot.

## Audits
1. **OG content**: `og:title`, `og:description`, `og:url`, `og:type` present and non-empty; `og:url` matches the canonical; `og:type` sane for the page (e.g. `article` vs `website`).
2. **OG image**: `og:image` present, ~1200x630 (1.91:1) and >=200x200, and **reachable** (HTTP 200, image content-type, absolute URL).
3. **Twitter/X**: `twitter:card` (prefer `summary_large_image`); `twitter:title`, `twitter:description`, `twitter:image`. Twitter falls back to OG when these are absent — note when it is relying on OG.
4. **Fallback behavior**: when OG is absent entirely, record what crawlers would derive (`<title>`, meta description, first content `<img>`) so the finding shows the actual degraded card, not a guess.

## Fixes
- **Auto-fixable:** inject a complete OG + Twitter card block derived from the page's `<title>`/`<h1>`, meta description, canonical URL, and first in-content image. Additive and deterministic — show it as a diff against the source file and let the user apply or approve it.
- You **cannot create an image asset**. Wire `og:image`/`twitter:image` once a real path exists; until then leave a clearly-marked `TODO` placeholder (no invented URL or dimensions). Never fabricate title/description text — derive it from on-page content, or leave the user a `TODO`.

## Verification
Re-check after every fix, and show the command you ran:
- **Tags present:** the required `<meta property="og:*">` / `<meta name="twitter:*">` tags exist in the source you edited and are non-empty. Grep the file, or re-fetch the page and read its `<head>`.
- **Image reachable:** `og:image` returns HTTP 200 with an image content-type — e.g. `curl -sIL '<og:image URL>'`, then read the status line and `content-type`. Check the dimensions are ~1200x630.
- **No network:** if the fetch or the dimension probe is blocked, report that check as **blocked** and say why. Never record a check you could not run as a pass.

## Findings
This repo has no findings schema and nothing consumes a machine-readable one, so
report each finding inline in this shape:

```text
ID          og.missing_image
Status      fail | warn | pass | blocked
Severity    1 (cosmetic) to 3 (breaks the card entirely)
Fix         auto | proposed | manual
Observed    the exact tag(s) found on the page, or "absent"
Reproduce   the command, or the file:line, that shows it
Impact      a banded estimate plus your confidence — never a naked percentage
```

The three that come up most often:
- `og.missing_image` — no `og:image` (fail, severity 2, auto).
- `og.image_unreachable` — `og:image` set but returns non-200 or the wrong content-type (fail, severity 2, proposed).
- `twitter.no_card` — no `twitter:card`, so the page falls back to OG only (warn, severity 2, auto).

## Honesty
Social cards are a sharing / click-through signal with **near-zero direct ranking impact** — Google does not use OG tags as a ranking factor. They improve how shared links and AI-assistant previews render, not where the page ranks. Fix them for CTR and brand consistency; do not over-invest expecting SERP movement.
