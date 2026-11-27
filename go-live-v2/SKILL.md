---
name: go-live-v2
description: "Go-live readiness audit v2 for websites and web apps. A deterministic collector (Python script, read-only requests) runs the externally verifiable checks across 19 categories (infrastructure/DNS/email, security, SEO, GEO, legal/GDPR, company info, performance, UX, accessibility, monitoring, forms, links, hreflang, on-page SEO, images, E-E-A-T) and cross-checks sources (privacy policy vs. real vendors, SPF/DKIM vs. email provider, VAT number, cookies). The model then interprets the results, delegates SEO deep-dives to subagents and produces a ✅/⚠️/❌/🔲 checklist with P0-P3 priorities and changes since the last run. Use it when the user says: go-live v2, launch audit, check the site before launch, ready for production, site health check, launch checklist (also in Italian: audit di lancio, controlla il sito prima del lancio, pronto per produzione, checklist lancio)."
user-invokable: true
argument-hint: "[url-or-domain] [--config path/go-live.toml] [--save]"
license: MIT
metadata:
  version: "2.5.0"
  category: launch
  requires: "python3 >= 3.11 (standard library only)"
---

# Go-Live v2 — deterministic collection + interpretation

Evolution of `go-live` (v1.4). The **category definitions A-R, the priority rules (P0-P3), the email remediation
order, the DNSSEC note and the "Operational notes"** remain those of `~/.claude/skills/go-live/SKILL.md`:
re-read them when needed (sections "Step 3.2", "Priority logic", "Operational notes"). What changes here is the **method**:

| | v1 | v2 |
|---|---|---|
| Fact gathering | the model runs curl/dig/grep as it sees fit | **script** (`scripts/collect.py`), repeatable and model-free |
| Counts/score | estimated by the model | **computed by the script** |
| Page coverage | 1-2 pages | **sample from the sitemap** (default 24 pages, polite requests) |
| Cross-source consistency | prose in the notes | **category S**: privacy ↔ real vendors, SPF/DKIM ↔ provider, VAT number, cookies |
| History | none | **JSON for every run + comparison** with the previous one |
| Configuration | none | **`go-live.toml`** per site (providers, exceptions, thresholds) |
| Markets | Italy-centric | **profiles**: `it` (Italy) and `intl` (international/English sites: EU, UK, US) |

## Site profile: Italian vs. international (`profile`, `jurisdictions`)

`go-live.toml` has `profile = "it" | "intl" | "auto"` (default `auto`: `it` if `language = "it"` or the domain ends in `.it`,
otherwise `intl`). Ask the user which applies if you cannot tell. The profile changes **what the script checks**, not only the language:

| Area | `it` | `intl` |
|---|---|---|
| Company ID (F02, S04) | Italian VAT (P.IVA) with checksum | EU VAT, UK company number, US EIN (format only, no checksum); consistency across footer/privacy/cookie/terms |
| Company details (F01, F03, F07) | Srl/SpA…, REA / Registro Imprese | Ltd/LLC/Inc/GmbH…, company number/registered office; **❌ for EU/UK** sites, ⚠️ for US-only |
| Privacy content (E09) | controller, legal basis, retention, rights, **Garante**, extra-EU transfers, DPO | same core items plus per `jurisdictions`: **eu** (supervisory authority, international transfers, DPO), **uk** (ICO), **us** (CCPA/CPRA: California, categories of personal information, opt-out of sale/sharing) |
| US opt-out link (E12) | – | `"us"`: "Do Not Sell or Share My Personal Information" / "Your Privacy Choices" link; Global Privacy Control stays 🔲 manual |
| Accessibility statement (I05) | ❌ if missing | ⚠️ if missing (required for the public sector and, since 2025, many EU services under the European Accessibility Act; not required by ADA/Section 508) |
| Footer phone (F05) | `+39` | any international format |
| Browser locale | `it-IT` | `en-US` (`en-GB` for UK-only) |

Both profiles look for English and Italian URL paths (`/terms-of-service`, `/cookies`, `/about-us`, …). `jurisdictions` (default
`["eu"]`) applies to `intl` only, e.g. `jurisdictions = ["eu", "uk", "us"]`. Legal findings remain technical, never legal advice.

## Non-negotiable rules

- **Read-only.** No automatic fixes, no writes to the site/server/DNS. Report, then ask.
- **A check that was not run or that failed is not a passed check.** If the script reports `[ERROR…]`, `Z00` or 🔲, do not turn it into ✅/❌.
- **Do not recompute the counts:** use the script's.
- **Manually verify heavy findings before reporting them** (P0 and ❌): one second, independent command
  (`dig +short … @1.1.1.1`, `curl`) is enough. A single local DNS failure is NOT a broken link/domain.
- **Legal/GDPR:** technical findings only, never legal opinions.
- **Verify exact identifiers before recommending them** (including SPF, DKIM selectors): resolve them with `dig`.

## Process

### Step 0 — Configuration

Look, in order, for: the `--config` argument, `./go-live.toml`, `./.claude/go-live.toml`, `../go-live.toml`.
If none exists, create a draft from `~/.claude/skills/go-live-v2/templates/go-live.toml`, filling in domain/URL
(from the project files or by asking), and **ask the user to confirm** the fields you cannot infer:
`[email].providers`, `auth_via_email`, `[legal].expected_subprocessors`. Save it next to the project (not inside a repo
without asking). If the user passes only a URL, use `--url`.

### Step 1 — Collection (script)

```bash
python3 ~/.claude/skills/go-live-v2/scripts/collect.py --config <go-live.toml> --browser --md
```
Without `--browser` it takes about 1 minute (polite requests, ~1 per second); with `--browser` (recommended) about 2.5 minutes,
because it adds Chromium, axe-core and Lighthouse: use a generous timeout (10 minutes) or run it in the background. It writes
`~/go-live-test/<domain>/<date>.json` and `.md`, and prints the Markdown report. `--no-history` skips the comparison with the previous run.

### Step 2 — Project code (if you are inside a project)

If the current folder is a project (package.json, next.config, etc.), run the code scan described in
`go-live/SKILL.md` Step 1-2: it shows what cannot be seen from outside (header configuration, banner/consent
components, rate limiting, non-hardcoded `.env`, dependencies → real sub-processors). **Cross-check** with the script:
dependencies/services in the code that do not appear in the privacy policy's list are P0 (S01).

### Step 3 — SEO deep-dives with subagents

Use the **`Agent`** tool (not `Task`) with `subagent_type`, in parallel, passing the path of the JSON and **only
what the script cannot know** (content quality, E-E-A-T, in-depth schema, GEO):

| Subagent | Ask for |
|---|---|
| `seo-technical` | crawlability, indexability, JS rendering, mobile (the script already has robots/sitemap/canonical) |
| `seo-schema` | in-depth Schema.org validation and missing markup |
| `seo-geo` | passage citability, AI visibility |
| `seo-content` | quality, E-E-A-T, thin content, only if there are articles/guides |
| `seo-local` / `seo-ecommerce` | only if the site requires it |

`seo-images` and `seo-hreflang` exist as **skills**, not as agents: invoke the skill or skip it (the script covers the basics).
Sample prompt: `URL: …  Data already collected: <json>. Return ONLY the points beyond the facts already collected, in ✅/⚠️/❌/🔲 format, max 300 words. Do not run a standalone audit.`

### Step 4 — Report

**Language:** the script writes check titles, evidence and headings in **Italian** for the `it` profile and in **English** for `intl`
(`output_language` in the config or `--lang it|en` override this). Write the final report in the
**user's language** (that of the conversation or the one explicitly requested, e.g. "report in English"; when in doubt,
the last message), **translating** the script's texts when they differ. Untranslated fragments in English output stay in Italian: translate them yourself. Do not translate: check IDs (A01, S02…), commands, URLs,
technical values, DNS record/header names, status icons (✅ ⚠️ ❌ 🔲) and the counts/score. The `.md` file saved by
`collect.py` follows the script language; the one you save with `--save` (Step 5) follows the report's language.

1. **Header** and **SCORE** from the script (copy them as they are).
2. The categories A-S from the script, with the subagents' additional points marked `(seo-xxx)` and those from the code scan marked `(code)`.
3. **Priorities P0-P3**: those from the script, reordered with your judgment; for every P0 and ❌: proof (the command/result), impact, proposed fix.
4. **Interpretation** (brief): common causes, recommended order of interventions (for email: SPF → DKIM → DMARC in two phases, as in v1), what is needed to close the 🔲 items (browser, GSC/GA4 access, email delivery test).
5. **Changes** since the last run (if any).
6. Close with the **10 recommended interventions** in order.

### Step 5 — Saving

If `--save` is given or the user agrees: write `GO-LIVE-CHECKLIST.md` in the project folder with header, categories,
score and a "Changelog" section (regressions/improvements by date).

## AI agent readiness (category D, D05–D12)

Added in 2.1.0 based on the "Is Agentic" checks. Read-only requests only (a few extra `GET`s with
`Accept: text/markdown`).

| ID | Check | Notes |
|---|---|---|
| D05 | 404 with Markdown body | status 404, `Content-Type: text/markdown`, ≥ 20 characters and a link to docs/sitemap/`llms.txt` |
| D06 | Markdown negotiation on the home page | `text/markdown` + `Vary: Accept`; with `Accept: text/html` it stays HTML |
| D07 | Same as D06 on 3 sitemap pages | |
| D08 | "When to use" section | in `llms.txt`, or `/AGENTS.md`; ≥ 150 characters of use cases |
| D10 | Trust pages | about, contact, privacy with ≥ 500 characters of text (threshold `trust_min_chars`) |
| D11 | The browser never receives Markdown | a browser `Accept` header and `*/*` must return HTML: protects against caches serving Markdown to users |
| D12 | Brand discoverability | always 🔲: needs a web search / Search Console |

D05, D06, D07 and D11 apply only if the site serves Markdown: with `[agent].markdown` unset the skill detects it
from the home page and, if the site does not serve it, marks them ➖ (optional). With `markdown = true` its absence becomes a failure.
Organization (`contactPoint`, `address`) is already covered by R02–R05.

### Optional step: Is Agentic (`--isagentic`) — recommended for content sites

`collect.py --isagentic` (or `[agent].isagentic = true`) reads the latest public report from
[is-agentic.com](https://is-agentic.com) (Vercel, Ora engine) with `GET /api/v1/report?url=<domain>` (OpenAPI:
`https://is-agentic.com/openapi.json`). **Read-only: it does not start scans** (the API does not allow it and the
`is-agentic` CLI only scans if no report exists); to refresh the result after a site change, rerun the scan
from the web page. The domain is sent to is-agentic.com: for this reason it is off by default, prints a warning
on stderr and adds a note to the report. Limit: 120 requests/min per IP, no key.

- The score (0-100: Essential 80, Recommended 20, Bonus up to 5) **excludes non-applicable checks**, so it does not penalize
  sites without an API: it is the right measure for a content site (unlike `ax`).
- **Y01** score, per-tier breakdown, applicable checks and **scan age**; with `isagentic_min_score` (default 90)
  it becomes ✅/⚠️, and it flags "possibly stale" beyond `isagentic_max_age_h` (default 24 h).
- **Y-<id>** one check for each issue in the report: failed Essential = ❌ P1, Recommended = ⚠️ P2, Bonus = P3, with
  Ora's evidence and recommendation.
- No report for the domain: Y01 🔲 with an invitation to scan from is-agentic.com. Quota exhausted or unreadable response: **Z04** 🔲.

### Optional step: Ora `ax` (`--ax`) — SENDS THE DOMAIN TO AN EXTERNAL SERVICE (of little relevance for sites without an API)

`collect.py --ax` (or `[agent].ax = true`) runs `npx --yes ax@0.10.1 audit <url> --json` (Ora's CLI, the same
service as the "Is Agentic" scanner). **It is the only step that breaks the "everything local" rule: the domain is sent to
ora.ai**; for this reason it is off by default, prints a warning on stderr and adds a note to the report. No API key,
no tunnel (the `ORA_*` environment variables are ignored), pinned package version.

- **X01** `ax` score and grade, with per-level scores. It is informational 🔲; with `ax_min_score` it becomes ✅/⚠️.
- **X-<id>** Ora's "top fixes" (default 6), 🔲 P3 with the recommendation and estimated points.
- `--ax-force` bypasses Ora's cache (budget: 6 forced scans per day).
- If `npx` is missing, times out or Ora returns an error: **Z03** (🔲), not a site failure.

How to read it: the `ax` model is built for products with APIs (MCP, OAuth, OpenAPI, SDKs, agentic payments). On a
content site the absolute score is low by construction (bollette.it: 37/100 with Is Agentic at 98). What matters are the
applicable top fixes (Link header, `.md`, frontmatter, schema, sameAs), not the number. For this reason the results stay 🔲 and do not
enter the ✅/⚠️/❌ count.

## Browser module (`--browser`, `scripts/browser.py`)

Headless Chromium (Playwright) in the skill's `.venv` environment, plus `axe-core` and `lighthouse` in `node_modules`.
It does not submit forms or change anything. It checks: a real cookie banner ("Reject" button at the first level), cookies and data
submissions **before** consent (distinguishing the loading of `gtag.js`, normal with Consent Mode, from real `/g/collect` submissions),
the effect of "Reject" and "Accept", cookies set versus the cookie policy, CSP/JS errors in the console, failed requests,
lab LCP/CLS/TBT, **axe-core** (WCAG 2.2 AA, contrast), keyboard navigation and skip links, mobile layout
(horizontal scrolling, touch targets), **Lighthouse** mobile and desktop (Performance, Accessibility, Best Practices, SEO).
The data are **lab data, from the audit server**: they are not real user data (CrUX/RUM). Screenshots in
`~/go-live-test/<domain>/shots/`. If it is not installed (`.venv` missing), the run continues with `Z02` and the 🔲 items in their place.

## Execution: on request only

The skill has **no automatic or periodic execution**: it runs only when the user asks
(`/go-live-v2` or the `collect.py` command). Do not suggest timers or cron jobs and do not install any.

Optional: `--notify` sends a Telegram alert at the end of the run **only if something got worse** compared with the previous
run, the certificate expires within 30 days, or it is the first run (`[notify].mode = "always"` to receive it every time).
It works only if `~/.config/go-live/telegram.env` exists (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, permissions 600) with a
dedicated bot created with @BotFather; otherwise the alert is written to `~/go-live-test/<domain>/last-notify.txt`. Do not use the
tokens of trading bots.

## What the script cannot see (stays 🔲 or Step 2/3)

Real user data (CrUX/INP), Search Console and GA4 data, actual email delivery, backup/rollback,
server-side validation and rate limiting of forms, screen reader testing, legal review.

## Examples

```
/go-live-v2                         → audit of the current project (looks for go-live.toml)
/go-live-v2 bollette.it             → audit with the given domain
/go-live-v2 --config ../go-live.toml --save
```
