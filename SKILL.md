---
name: go-live
description: "Go-live readiness agent for web apps and sites. Audits all launch-critical activities across 18 categories: infrastructure/DNS, security, SEO, GEO/AI, legal/GDPR, company info, performance, content/UX, accessibility, monitoring, email, forms/anti-spam, link checker, hreflang, backup, SEO on-page, image SEO, E-E-A-T. For SEO-specific categories (C, D, N, P, Q, R) delegates to specialist subagents (seo-technical, seo-schema, seo-geo, seo-images, seo-hreflang, seo-local, seo-ecommerce, seo-content) for deeper analysis. Produces a prioritized checklist with ✅/⚠️/❌/🔲 status. Run at any time to track launch readiness and identify blockers. Invoke when user says: go-live, go live, launch checklist, ready for production, or similar (also in Italian: checklist lancio, pronto per produzione)."
user-invokable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: bollette.it
  version: "1.5.0"
  category: launch
---

# Go-Live Readiness Audit

## Purpose

Verify that a site/app is ready for production launch, by monitoring all critical activities. Usable both the first time (onboarding) and as a periodic check (monitoring).

---

## Process

### Step 1 — Gather project context

Read (in parallel):
- `CLAUDE.md`, `AGENTS.md`, `.claude/` — project instructions
- `package.json` (or `requirements.txt`, `go.mod`, etc.) — framework and dependencies
- `next.config.ts` / `next.config.js` / `nginx.conf` / `_headers` — security config
- `src/app/layout.tsx` or the main layout file — GA4, global meta
- `public/` — robots.txt, sitemap.xml, llms.txt, favicon files

**Detect**:
- Framework: Next.js / Nuxt / SvelteKit / Astro / Express / Django / static
- Site URL (from CLAUDE.md, package.json `homepage`, or ask the user)
- Stack: TypeScript/JS, Python, Go, etc.

If the URL is not available in the project, ask the user: "What is the site's live URL?"

### Step 2 — Codebase scan (automatic grep)

Run the following checks by reading the project files:

**Security (search in config files)**:
```bash
grep -r "Strict-Transport-Security" . --include="*.ts" --include="*.js" --include="*.conf" -l
grep -r "Content-Security-Policy" . --include="*.ts" --include="*.js" --include="*.conf" -l
grep -r "X-Frame-Options" . --include="*.ts" --include="*.js" -l
grep -r "X-Content-Type-Options" . --include="*.ts" --include="*.js" -l
grep -r "Referrer-Policy" . --include="*.ts" --include="*.js" -l
```

**SEO Foundation**:
```bash
# robots.txt
find . -name "robots.txt" -not -path "*/node_modules/*"
find . -name "robots.ts" -not -path "*/node_modules/*"
# sitemap
find . -name "sitemap.xml" -not -path "*/node_modules/*"
find . -name "sitemap.ts" -not -path "*/node_modules/*"
# llms.txt
find . -name "llms.txt" -not -path "*/node_modules/*"
# Google Search Console meta tag
grep -r "google-site-verification" . --include="*.tsx" --include="*.ts" --include="*.html" -l
# GA4
grep -r "G-[A-Z0-9]" . --include="*.tsx" --include="*.ts" --include="*.html" -l
# Canonical
grep -r "canonical" . --include="*.tsx" --include="*.ts" -l
# Schema.org
grep -r "application/ld+json" . --include="*.tsx" --include="*.ts" -l
# OG tags
grep -r "openGraph\|og:image\|og:title" . --include="*.tsx" --include="*.ts" -l
# Twitter/X card
grep -r "twitter:card\|twitter:title\|twitter:image" . --include="*.tsx" --include="*.ts" --include="*.html" -l
# Hreflang
grep -r "hreflang" . --include="*.tsx" --include="*.ts" --include="*.html" -l
```

**Legal & GDPR**:
```bash
# Legal pages (Next.js App Router)
find . -path "*/app/privacy*" -name "page.tsx"
find . -path "*/app/termini*" -name "page.tsx"
find . -path "*/app/cookie*" -name "page.tsx"
# Cookie banner
grep -r "CookieBanner\|cookie-banner\|cookieBanner" . --include="*.tsx" --include="*.ts" -l
# Consent Mode v2
grep -r "consent.*update\|gtag.*consent" . --include="*.tsx" --include="*.ts" -l
# Privacy email
grep -r "privacy@" . --include="*.tsx" --include="*.ts" --include="*.html" -l
```

**Company info (footer)**:
```bash
grep -r "P\.IVA\|VAT\|partita iva\|società\|Srl\|SpA\|Ltd\|GmbH" . --include="*.tsx" --include="*.ts" --include="*.html" -l
grep -r "Via \|Piazza \|Viale \|Street \|Address" . --include="*.tsx" --include="*.ts" -l
# Phone
grep -r "tel:\|telefon\|phone\|+39" . --include="*.tsx" --include="*.ts" --include="*.html" -l
```

**Content & UX**:
```bash
# 404 page
find . -name "not-found.tsx" -o -name "404.tsx" -o -name "404.html" | grep -v node_modules
# Error page
find . -name "error.tsx" -o -name "500.tsx" -o -name "500.html" | grep -v node_modules
# Favicon
find ./public -name "favicon*" -o -name "icon*" 2>/dev/null | head -10
# Copyright year up to date
grep -rn "©\|&copy;\|copyright" . --include="*.html" --include="*.tsx" | grep -E "202[0-3]" | head -5
```

**Accessibility**:
```bash
# Skip link
grep -r "skip-link\|skip-to-content\|skipLink\|skip-main" . --include="*.html" --include="*.tsx" --include="*.ts" -l
# ARIA labels
grep -r "aria-label\|aria-labelledby" . --include="*.html" --include="*.tsx" -l
# Images without alt (flag the suspicious ones)
grep -rn "<img " . --include="*.html" --include="*.tsx" | grep -v 'alt=' | head -5
# HTML without lang attribute
grep -rn "<html " . --include="*.html" | grep -v 'lang=' | head -5
# Accessibility statement
find . \( -name "accessibility*" -o -name "accessibilita*" \) -not -path "*/node_modules/*"
# Focus visible in CSS
grep -r ":focus\|:focus-visible" . --include="*.css" -l
```

**Transactional email**:
```bash
grep -r "smtp\|nodemailer\|PHPMailer\|sendmail\|mail(" . --include="*.php" --include="*.ts" --include="*.js" -l
grep -r "send_mail\|sendMail\|send-mail" . --include="*.php" --include="*.ts" --include="*.html" -l
```

**Forms & Anti-spam**:
```bash
grep -r "honeypot\|recaptcha\|hcaptcha\|turnstile" . --include="*.php" --include="*.ts" --include="*.html" --include="*.tsx" -l
grep -r "rate.limit\|rateLimit\|throttle" . --include="*.php" --include="*.ts" -l
```

**Hreflang**:
```bash
grep -r "hreflang" . --include="*.html" --include="*.tsx" --include="*.ts" -l
# Check pairs (every page must declare all languages)
grep -rn 'hreflang=' . --include="*.html" | head -10
```

**Monitoring**:
```bash
grep -r "sentry\|@sentry\|Sentry" . --include="*.ts" --include="*.tsx" --include="*.json" -l
grep -r "uptimerobot\|betterstack\|cronitor\|statuspage" . --include="*.ts" --include="*.tsx" -l
```

**SEO On-Page**:
```bash
# H1 presence and uniqueness
grep -rn "<h1" . --include="*.html" --include="*.tsx" | head -5
# OG image dimensions declared
grep -rn "og:image:width\|og:image:height" . --include="*.html" --include="*.tsx" | head -5
# noindex/nofollow usage
grep -rn "noindex\|nofollow" . --include="*.html" --include="*.tsx" | grep -v node_modules | head -10
# URL structure: no underscores in routes
find . -path "*/app/*" -name "page.tsx" | grep "_" | grep -v node_modules | head -5
```

**Image SEO**:
```bash
# Images without alt
grep -rn "<img " . --include="*.html" --include="*.tsx" | grep -v 'alt=' | head -10
# Images without lazy loading
grep -rn "<img " . --include="*.html" --include="*.tsx" | grep -v 'loading=' | grep -v 'LazyLoad\|lazy' | head -5
# WebP/AVIF usage
grep -r "\.webp\|\.avif\|type=\"image/webp\"\|type=\"image/avif\"" . --include="*.html" --include="*.tsx" -l
# Image sitemap
find . -name "sitemap*image*" -o -name "image*sitemap*" | grep -v node_modules | head -3
```

**E-E-A-T & Trust**:
```bash
# About page
find . \( -path "*/app/about*" -o -path "*/app/chi-siamo*" \) -name "page.tsx" | grep -v node_modules | head -3
# Author pages
find . \( -path "*/app/author*" -o -path "*/app/autore*" \) -name "page.tsx" | grep -v node_modules | head -3
# ethicsPolicy / editorial policy in Schema.org
grep -r "ethicsPolicy\|editorial\|codice-etico" . --include="*.tsx" --include="*.ts" --include="*.html" -l
# sameAs social profiles in Schema.org
grep -r "sameAs" . --include="*.tsx" --include="*.ts" --include="*.html" -l
# Author bylines
grep -r "author\|byline\|firmato\|redazione" . --include="*.tsx" --include="*.ts" -l | head -5
```

### Step 3 — HTTP check on the live domain

Run the HTTP checks against the site URL:

```bash
# Security headers
curl -sI "https://$URL" | grep -iE "(strict-transport|content-security|x-frame|x-content-type|referrer-policy|permissions-policy)"

# HTTP→HTTPS redirect
curl -sI "http://$URL" | grep -i "location"

# robots.txt reachable
curl -s "https://$URL/robots.txt" | head -5

# sitemap.xml reachable
curl -s "https://$URL/sitemap.xml" | head -3

# llms.txt reachable
curl -s "https://$URL/llms.txt" | head -3

# GSC meta tag
curl -sL "https://$URL" | grep -i "google-site-verification"

# SSL info
curl -sI "https://$URL" --max-time 5 | head -3

# Basic link checker (internal links only)
wget --spider -r --no-parent -q "https://$URL" 2>&1 | grep "404\|broken" | head -10

# SEO On-Page: H1 and og:image dimensions
curl -sL "https://$URL" | grep -iE "<h1|og:image:(width|height)"

# E-E-A-T: About and Author pages
curl -sI "https://$URL/about" --max-time 5 | head -2
curl -sI "https://$URL/chi-siamo" --max-time 5 | head -2
curl -sI "https://$URL/author" --max-time 5 | head -2
```

### Step 3.2 — DNS & Email deliverability (always, if there is a domain)

⚠️ **These checks must be run, not left as 🔲.** SPF/DKIM/DMARC are checklist items that are easy to
mark "to be verified by hand" and then never verify: on a real project a **completely missing** SPF
went unnoticed for months exactly this way. It is three commands: run them.

🚨 **Use DNS-over-HTTPS, not `dig`.** In sandboxed/corporate environments `dig` fails silently,
returning **empty** output, indistinguishable from "record absent". Verified on a real case: `dig` returned
empty for MX and DMARC, while both existed — an audit based on `dig` would have declared them missing.
DoH goes over HTTPS and works around the problem.

⚠️ **Extract only the `Answer` section.** For a non-existent record (NODATA) the response still contains a
`"data"` — the **SOA** in the `Authority` section. A generic `grep '"data"'` mistakes it for a record
found: when tested, it reported "DKIM present" for 9 selectors that all did not exist. `ans()` below avoids this.

```bash
D="$URL"   # bare domain, without https:// or www

# Returns ONLY the records in the Answer section.
# Empty = record truly absent. Failed query = says so explicitly, so you don't mistake it for "absent".
ans() {
  curl -s -m 20 "https://dns.google/resolve?name=$1&type=$2" | python3 -c '
import sys, json
try:
    d = json.load(sys.stdin)
except Exception:
    print("[ERROR: no DNS response - do not conclude anything]"); sys.exit(1)
st = d.get("Status")
if st == 3:
    print("[NXDOMAIN: the name does not exist]"); sys.exit(0)
if st != 0:
    print("[QUERY FAILED Status=%s - do not conclude anything]" % st); sys.exit(1)
for a in d.get("Answer", []):
    print(a["data"])
'
}

# ── Sanity check: does the DNS chain respond?
ans "$D" A

# ── SPF: there must be exactly ONE v=spf1 record on the apex
ans "$D" TXT | grep -i "v=spf1"

# ── DMARC
ans "_dmarc.$D" TXT | grep -i "v=DMARC1"

# ── MX (if the domain receives mail)
ans "$D" MX

# ── DKIM: selectors cannot be guessed from outside.
#    Try a few common ones; absence does NOT prove it is missing → check in the provider's console.
for s in default google selector1 selector2 k1 mail smtp s1 s2; do
  r=$(ans "$s._domainkey.$D" TXT | grep -i "v=DKIM1\|p=" | head -1)
  [ -n "$r" ] && echo "DKIM $s → ${r:0:70}"
done

# ── If SPF exists: count the DNS lookups (hard limit = 10, beyond which SPF returns permerror)
ans "$D" TXT | grep -i "v=spf1" | grep -o "include:[^ \"]*" | wc -l
```

`ans()` tells the three cases apart on its own: **empty output** = record absent (NODATA, `Status:0` without
`Answer`) · **`[NXDOMAIN]`** = the name does not exist · **`[QUERY FAILED]`/`[ERROR]`** = you have no data,
so write nothing in the report. If a query fails, recheck with
`dig +short <type> <name> @1.1.1.1` as a second source; if the two disagree, trust DoH.

**How to evaluate the results:**

| Result | Status | Note |
|---|---|---|
| No `v=spf1` | ❌ | Serious if the site sends email. **Critical** if authentication is via magic link / OTP: the email *is* the login, if it goes to spam the user cannot get in and does not report it |
| Two or more `v=spf1` records | ❌ | They invalidate each other: SPF results in permerror. Merge them into one |
| SPF with `?all` or without `all` | ⚠️ | No effective policy |
| SPF with >10 `include:` | ❌ | Lookup limit exceeded, SPF fails |
| No `_dmarc` | ❌ | |
| DMARC `p=none` **without** `rua=` | ⚠️ | It neither protects nor collects reports: decorative |
| DMARC `p=quarantine`/`reject` but no SPF | 🔴 | **Blocks the site's own legitimate emails** |
| MX present but no SPF | ❌ | Domain that receives and sends without authentication |

**Correct remediation order** — always include it in the report, because reversing it causes an email outage:

1. First **SPF**, including *all* senders (transactional provider **and** mailbox provider)
2. Then **DKIM** from the provider's console (CNAME/TXT records to publish)
3. **DMARC in two phases**: `p=none; rua=mailto:…` for 2-4 weeks → read the reports → only then
   `p=quarantine`. Never raise the policy before SPF and DKIM are verified and aligned
4. The mailbox given in `rua=` **must exist**, otherwise the reports bounce

> ⚠️ **Verify the exact `include:` values before recommending them.** Providers' SPF hostnames are
> easy to get wrong from memory: in a real case `_spf.qboxmail.com` (with underscore, suggested from memory)
> **does not exist** — the valid one is `spf.qboxmail.com`. Always check that the include really resolves
> before putting it in a report: `dig +short TXT spf.<provider>.com`

**Do not confuse an unsigned zone with broken DNSSEC.** A `SERVFAIL` that disappears with `dig +cd` looks like
an orphaned DS, but before declaring it, check that the DS exists:

```bash
curl -s "https://dns.google/resolve?name=$D&type=DS"   # no "Answer" ⇒ no DS ⇒ insecure zone, ok
curl -s "https://dns.google/resolve?name=$D&type=A"    # Status:0 ok · 2 SERVFAIL · 3 NXDOMAIN
```

`AD:false` means "not authenticated", **not** "error". If there is no DS, DNSSEC is not in play and the
SERVFAIL comes from the local network of whoever is investigating.

### Step 3.5 — SEO specialist delegation (if a URL is available)

When a live URL is available, launch the following subagents **in parallel** with the Agent tool:

**Always (for any site with a live URL):**

| Subagent | Sections covered | Prompt to pass |
|---|---|---|
| `seo-technical` | C (robots/sitemap/canonical), P (URL structure, noindex) | "Technical SEO audit for [URL]. Focus: crawlability, indexability, URL structure, mobile, JS rendering. Output: ✅/❌/⚠️ for each check, max 400 words." |
| `seo-schema` | C (Schema.org), R (contactPoint, sameAs, address) | "Detect and validate Schema.org for [URL]. Output: types found, critical errors, missing markup. Max 300 words." |
| `seo-geo` | D (llms.txt, AI crawlers, AI visibility) | "GEO/AI visibility analysis for [URL]. Focus: llms.txt compliance, robots.txt AI policies, AI Overviews readiness. Max 300 words." |
| `seo-images` | Q (alt text, WebP/AVIF, lazy loading, og:image) | "Image SEO audit for [URL]. Focus: alt text, modern formats, lazy loading, og:image dimensions. Max 300 words." |

**Conditional (launch only if detected in Step 1):**

| Condition detected | Subagent to add |
|---|---|
| `hreflang` in the code or evidently multilingual | `seo-hreflang` |
| Local business site (address, opening hours, phone) | `seo-local` |
| E-commerce site (WooCommerce, Shopify, /prodotti, /shop) | `seo-ecommerce` |
| Blog / news / articles with authors | `seo-content` |
| Specific non-homepage URL passed as an argument | `seo-page` |

**How to invoke the subagents:**

Use the Agent tool with `subagent_type` equal to the subagent's name (e.g. `"seo-technical"`). Pass as `prompt`:
```
URL: [URL]
[focus description from the "Prompt to pass" column of the table]
You are called by the go-live audit: return ONLY the checks relevant to the indicated sections, in ✅/❌/⚠️/🔲 format. Do not produce a standalone full audit.
```

**Integrating the results:**
- Use the `seo-technical` results to fill sections **C** and **P**
- Use the `seo-schema` results for the Schema.org part of **C** and for **R**
- Use the `seo-geo` results for section **D**
- Use the `seo-images` results for section **Q**
- Use the conditional subagents' results for their respective sections (**N**, **R**)
- Your grep/curl checks from Steps 2-3 remain valid for the non-SEO sections (A, B, E, F, G, H, I, J, K, L, M, O)

---

### Step 4 — Analysis of results and report

**Report language:** write the report (section titles, descriptions, impact, proposed fixes) in the **user's
language**: the one they wrote in or explicitly asked for (e.g. "report in English"). When in doubt,
use the language of the last message. Leave check IDs, commands, URLs, technical values and status icons
(✅ ⚠️ ❌ 🔲) unchanged. The output template below is written in English: adapt it to the user's language, do not copy it verbatim.

For each item, assign a status:
- **✅** — implemented and verified
- **⚠️** — partial or needs attention
- **❌** — missing
- **🔲** — requires manual verification (not automatically verifiable)

---

## Report — Output structure

Produce the following format (adapt the values found):

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 GO-LIVE CHECKLIST — [Project Name]
   URL: [url] | Framework: [framework] | Date: [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### A. INFRASTRUCTURE & DNS
[✅/❌] HTTPS active and SSL valid
[✅/❌] HTTP → HTTPS redirect (301/308)
[✅/❌] www → apex redirect (or vice versa)
[🔲] DNS: A record propagated
[✅/❌] Domain email: MX configured                           ← Step 3.2, verified with DoH
[✅/❌] SPF: present, single, ≤10 lookups                     ← Step 3.2, verified with DoH
[✅/❌] DMARC: present, with rua= for reports                 ← Step 3.2, verified with DoH
[✅/❌/🔲] DKIM: selectors published                          ← 🔲 only if the selectors cannot be inspected

### B. SECURITY
[✅/❌] HSTS (Strict-Transport-Security)
[✅/❌] CSP (Content-Security-Policy)
[✅/❌] X-Frame-Options: DENY
[✅/❌] X-Content-Type-Options: nosniff
[✅/❌] Referrer-Policy
[✅/❌] Permissions-Policy
[🔲] Rate limiting on sensitive APIs
[🔲] No sensitive data in frontend JS bundle

### C. SEO FOUNDATION
[✅/❌] robots.txt present and reachable
[✅/❌] sitemap.xml present and reachable
[✅/❌] Canonical URL on key pages
[✅/❌] Meta title and description (global)
[✅/❌] OG tags (og:title, og:description, og:image)
[✅/❌] Twitter/X card tags (twitter:card, twitter:title, twitter:image)
[✅/❌] Hreflang (if multilingual site — IT/EN, x-default)
[✅/❌] Schema.org: Organization/WebSite on homepage
[✅/❌] Schema.org: page-specific (Article, HowTo, FAQ, etc.)
[✅/❌] GA4 configured ([measurement ID])
[⚠️/❌] Google Search Console: meta tag [present/absent]
[🔲] Google Search Console: verification completed
[🔲] GA4 linked to GSC

### D. GEO / AI VISIBILITY
[✅/❌] llms.txt present
[✅/❌] llms.txt spec-compliant (H1 + absolute Markdown links)
[✅/❌] robots.txt does not block AI crawlers (GPTBot, ClaudeBot, etc.)
[🔲] Answer-first paragraphs in the main guides
[🔲] Citable content (source, date, author)

### E. LEGAL & GDPR
[✅/❌] Privacy Policy (/privacy)
[✅/❌] Terms and Conditions (/termini)
[✅/❌] Cookie Policy (/cookie)
[✅/❌] Cookie Banner present
[✅/❌] Consent Mode v2 (analytics denied by default)
[✅/❌] Consent withdrawal accessible from the cookie policy
[✅/❌] Privacy email (privacy@domain) present
[🔲] Data Controller identified in the Privacy Policy
[🔲] GDPR: legal basis defined for each processing activity
[🔲] GDPR: data retention policy defined
[🔲] GDPR: DPO appointed (if applicable)

### F. COMPANY INFO
[✅/❌] Footer: company/legal entity name
[✅/❌] Footer: VAT number
[✅/❌] Footer: registered office address
[✅/❌] Footer: contact email
[✅/❌] Footer: phone number (if relevant to the business)
[✅/❌] Footer: legal links (Privacy, Terms, Cookie)

### G. PERFORMANCE
[🔲] Lighthouse Performance ≥ 90
[🔲] LCP < 2.5s
[🔲] INP < 200ms
[🔲] CLS < 0.1
[✅/❌] Optimized images (WebP/AVIF or next/image)
[✅/❌] Optimized fonts (display: swap / next/font)
[🔲] JS bundle < 200kB gzipped (first load)

### H. CONTENT & UX
[✅/❌] Custom 404 page
[✅/❌] Custom error page (500)
[✅/❌] Favicon and app icons
[✅/❌] OG image for social sharing
[✅/❌] Copyright year in footer up to date
[🔲] Homepage optimized for primary keyword
[🔲] Main landing pages completed
[🔲] Competition analysis done
[🔲] Long-tail content strategy defined

### I. ACCESSIBILITY
[✅/❌] lang attribute on the <html> element
[✅/❌] Skip link ("Skip to content") present
[✅/❌] All <img> tags have an alt attribute
[✅/❌] ARIA landmarks (nav, main, footer) labeled
[✅/❌] Accessibility statement present (/accessibility)
[✅/❌] :focus / :focus-visible defined in CSS
[🔲] Keyboard navigation verified (Tab, Enter, Esc)
[🔲] Color contrast ≥ 4.5:1 (WCAG 2.1 AA)
[🔲] Correct heading hierarchy (h1 → h2 → h3, no skips)
[🔲] Forms with correctly associated labels
[🔲] Screen reader testing (NVDA / VoiceOver)
[🔲] Lighthouse Accessibility ≥ 90

### J. MONITORING
[✅/❌] Error monitoring (Sentry or equivalent)
[🔲] Uptime monitoring configured (UptimeRobot, BetterStack, etc.) — **HTTP + DNS** check from an
     external vantage point; without an independent source you cannot tell an outage from a local
     network problem, nor how long it lasted
[🔲] Downtime alerts (email/Slack)
[🔲] Production logs accessible
[🔲] Scheduled KPI dashboard / analytics review

### K. TRANSACTIONAL EMAIL
[✅/❌] SMTP configured (credentials in .env, not hardcoded)
[✅/❌] Contact form: email sending works (manual test)
[✅/❌] SPF/DKIM for the sender domain (not just MX) — see §A, Step 3.2
[✅/❌] SPF covers **all** senders: transactional provider *and* mailbox provider
[🔲] Email does not end up in spam (test with mail-tester.com)
[🔲] Real, monitored From: address (not a generic noreply)
[🔲] Reply-To configured correctly
[🔲] Receiving test on Gmail, Outlook, Apple Mail — on Gmail open "Show original": it must
     report `SPF: PASS` and `DKIM: PASS`

> If the product's authentication is via **magic link / email OTP**, SPF and DKIM rise to **P0**:
> the email is not a notification, it is the login. Delivery to spam equals a user who cannot get in —
> and does not report it.

### L. FORMS & ANTI-SPAM
[✅/❌] Server-side validation on all forms
[✅/❌] Honeypot field or captcha present
[✅/❌] Rate limiting on the form endpoint
[✅/❌] No hidden fields exposing server info
[🔲] Submission test with malformed data (SQL injection, XSS)
[🔲] Rapid multiple submission test (rate limit verified)

### M. LINK CHECKER
[✅/❌] No 404 internal links on the main pages
[✅/❌] No broken external links on the main pages
[🔲] Link verification on secondary pages (privacy, terms, etc.)
[🔲] Anchor links (#id) working

### N. HREFLANG (multilingual sites only)
[✅/❌] hreflang tags on all pages
[✅/❌] Every IT page links to the corresponding EN one (and vice versa)
[✅/❌] x-default defined on all pages
[✅/❌] Absolute URLs in hreflang hrefs (not relative)
[🔲] Verification with GSC or an online hreflang validator

### O. BACKUP & RECOVERY
[🔲] Automatic backups configured (files + database if present)
[🔲] Adequate backup frequency (daily for active sites)
[🔲] Rollback procedure documented and tested
[🔲] Backups kept off-site (not only on the server)

### P. SEO ON-PAGE
[✅/❌] Meta title: length 50-60 characters, primary keyword present
[✅/❌] Meta description: length 120-160 characters, implicit call-to-action
[✅/❌] H1: present and unique per page, contains the main keyword
[✅/❌] og:image:width ≥ 1200 and og:image:height ≥ 630 declared
[✅/❌] URL structure: lowercase, hyphen-separated, no underscores or parameters in the canonical
[✅/❌] noindex/nofollow: only on pages NOT meant for the index (thank-you/admin/staging)
[🔲] Primary keyword in H1, first paragraph and at least one H2
[🔲] Thin content: main pages with ≥ 300 words of body text
[🔲] Heading hierarchy: H1→H2→H3 without skips (to check on articles/landing pages)
[🔲] Internal links: key pages reachable in ≤ 3 clicks from the homepage
[🔲] Readable URLs: descriptive slugs (not /p=123 or /node/456)

### Q. IMAGE SEO
[✅/❌] Alt text on all <img> images (descriptive, not decorative)
[✅/❌] og:image present with declared dimensions ≥ 1200×630 px
[✅/❌] Modern image format: WebP or AVIF for content images
[✅/❌] Lazy loading: loading="lazy" attribute or equivalent library
[🔲] Descriptive filenames (no image001.jpg, no IMG_1234.png)
[🔲] Compressed images: < 200 KB per content image (check with PageSpeed)
[🔲] Responsive images: correct srcset and sizes for different screens
[🔲] Image sitemap (for news, e-commerce, visually dense portfolio sites)

### R. E-E-A-T & TRUST SIGNALS
[✅/❌] About page accessible and indexable
[✅/❌] Schema.org: contactPoint with email and/or phone
[✅/❌] Schema.org: sameAs with verified social profiles (LinkedIn, X/Twitter, etc.)
[✅/❌] Schema.org: address with physical address (for Organization/LocalBusiness)
[✅/❌] ethicsPolicy or editorial code declared (required for news and orgs)
[🔲] Visible author bylines (name, role/bio) on articles/posts
[🔲] Indexable author pages (/author/[slug]) with bio and profile links
[🔲] Publication date and last update visible on content
[🔲] Citations from authoritative external sources (check with GSC → Links)
[🔲] Wikipedia / Wikidata entry for established brands
[🔲] Awards, certifications or press mentions visible (trust badges)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SCORE: [N✅ done] / [N total] | [N❌ missing] | [N🔲 manual]

### 🔴 P0 — CRITICAL (blocks launch)
List here the ❌ in categories A, B, E with legal or security impact

### 🟡 P1 — HIGH PRIORITY (launch risk)
List here the ❌ in categories C (GSC, GA4), I (basic accessibility), J (monitoring), K (email), M (broken internal links),
P (missing H1, og:image < 1200×630), Q (images without alt), R (missing About page)

### 🟢 P2 — OPTIMIZATION (post-launch ok)
List here the ❌/⚠️ in categories L (anti-spam), N (hreflang), H (copyright), C (Twitter card),
P (thin content, heading hierarchy), Q (WebP/AVIF, lazy loading), R (author bylines, visible dates)

### ⚪ P3 — BACKLOG (nice-to-have)
List here the 🔲 for content strategy, long-tail, competition, screen reader tests, off-site backup, mail-tester,
Q (image sitemap, srcset), R (Wikipedia entry, external citations, awards)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 5 — Saving (optional)

Ask the user: "Do you want me to save the checklist in `GO-LIVE-CHECKLIST.md`?"

If yes, save in the project root with:
- Header: project name, URL, date, score
- All categories with current status
- A "Changelog" section to track progress over time

---

## Priority logic

### P0 — Critical (blocks launch)
- ❌ HTTPS not working
- ❌ Privacy Policy missing (GDPR legal requirement)
- ❌ Cookie Banner missing if analytics is used
- ❌ Consent Mode v2 not implemented with analytics
- ❌ CSP missing (XSS risk)
- ❌ HSTS missing (downgrade attack)
- ❌ **SPF missing on a domain that sends email** — and **always P0**, not P1, if authentication is via
  magic link / OTP: the email is the login, in spam means users who cannot get in
- 🔴 **DMARC `p=quarantine`/`reject` with SPF or DKIM missing** — it is already blocking the site's emails
- ❌ **Sub-processor list (Art. 28 GDPR) that omits vendors actually in use** — an omission weighs
  more than an error: it hides from the data subject who processes their data. Cross-check the privacy
  policy's list against the real dependencies (email provider, error monitoring, hosting, AI services)

### P1 — High priority
- ❌ Google Search Console not verified
- ❌ robots.txt or sitemap.xml missing
- ❌ 404 page missing
- ❌ Uptime monitoring not configured
- ❌ Footer without VAT number / legal details
- ❌ lang attribute missing on <html> (breaks screen readers)
- ❌ Images without alt (barrier for blind users)
- ❌ Accessibility statement missing
- ❌ Transactional email not working (silent contact form)
- ❌ Internal 404 links on the main pages

### P2 — Optimization (within 2 weeks of launch)
- 🔲 Lighthouse < 90
- 🔲 GA4 not linked to GSC
- ❌ llms.txt missing
- ❌ Schema.org missing on key pages
- 🔲 HSTS preload not submitted
- ❌ Anti-spam missing on contact form
- ❌ Hreflang missing (multilingual sites)
- ❌ Twitter/X card tags missing
- ❌ Copyright year not updated in footer
- ❌ og:image:width/height < 1200×630 (P. SEO ON-PAGE)
- ❌ Images without WebP/AVIF or without lazy loading (Q. IMAGE SEO)
- ❌ Author bylines or publication dates missing (R. E-E-A-T)
- ❌ sameAs social profiles missing in Schema.org (R. E-E-A-T)

### P3 — Backlog
- 🔲 Competition analysis
- 🔲 Long-tail content strategy
- 🔲 Per-page custom OG images
- 🔲 Advanced accessibility testing with a screen reader (NVDA/VoiceOver)
- 🔲 Color contrast audit with a dedicated tool
- 🔲 WCAG 2.1 AA certification (if public administration or public service)
- 🔲 Email test on Gmail, Outlook, Apple Mail (mail-tester.com)
- 🔲 Off-site backup configured
- 🔲 Link test on secondary pages (privacy, accessibility, etc.)
- 🔲 Image sitemap (Q. IMAGE SEO — for news, e-commerce, portfolio)
- 🔲 Responsive images srcset verified (Q. IMAGE SEO)
- 🔲 Wikipedia / Wikidata entry (R. E-E-A-T — for established brands)
- 🔲 Heading hierarchy audit on the main pages (P. SEO ON-PAGE)
- 🔲 Thin content audit: pages < 300 words to expand or noindex

---

## Framework adaptation

### Next.js App Router
- Security headers → `next.config.ts` headers()
- Legal pages → `src/app/[slug]/page.tsx`
- Cookie banner → `src/components/`
- Consent → `src/lib/consent.ts` or similar
- robots.txt → `public/robots.txt` or `app/robots.ts`
- sitemap → `public/sitemap.xml` or `app/sitemap.ts`
- 404 → `src/app/not-found.tsx`
- Error → `src/app/error.tsx`
- GA4 → `src/app/layout.tsx` (inline script)

### Static (HTML/Jekyll/Hugo)
- Security headers → `_headers` (Netlify/Cloudflare) or nginx.conf
- Legal pages → `/privacy.html`, `/terms.html`, `/cookie.html`
- 404 → `404.html`

### Express/Node.js
- Security headers → `helmet()` middleware or manual headers
- Legal pages → routes `/privacy`, `/terms`, `/cookie`

### Django
- Security headers → `settings.py` SECURE_* variables
- Legal pages → views/templates

---

## International / non-Italian sites

The checklist above is jurisdiction-neutral except where noted. For sites outside Italy, adapt as follows (the v2 skill automates this
with `profile = "intl"` and `jurisdictions`):

- **Legal pages:** also look for `/privacy-policy`, `/privacy-notice`, `/terms`, `/terms-of-service`, `/terms-and-conditions`, `/tos`, `/cookie-policy`, `/cookies`, `/accessibility-statement`, `/about-us`, `/contact`, not only `/privacy`, `/termini`, `/cookie`, `/chi-siamo`.
- **Company info (F):** replace "VAT number" with the local identifier — EU VAT number / commercial register entry (EU), Companies House number + registered office (UK; mandatory on the website), EIN or state registration (US; not mandatory on the site). Match the legal entity suffix (Ltd, LLC, Inc, GmbH, …) and use the local phone format, not only `+39`.
- **Privacy/GDPR (E):** EU/EEA → GDPR + ePrivacy (supervisory authority complaint, international transfers/SCCs/DPF, DPO). UK → UK GDPR + PECR (ICO). US → CCPA/CPRA (California rights, categories of personal information, "Do Not Sell or Share My Personal Information" / "Your Privacy Choices" link, Global Privacy Control honored — 🔲 manual). Other markets (e.g. Brazil LGPD, Canada PIPEDA, Switzerland nFADP): list the local requirement as 🔲 and flag it for legal review.
- **Accessibility (I):** the accessibility statement is mandatory for Italian/EU public sector and, since June 2025, for many EU consumer services (European Accessibility Act); in the US the reference is ADA / Section 508 / WCAG 2.1-2.2 AA. Mark it ⚠️ (not ❌) outside those cases.
- **Cookie consent:** opt-in required in EU/UK (a "Reject" button at the first layer is expected); US states are mostly opt-out, so the banner is optional but the opt-out link and GPC apply.
- **Language/hreflang (N):** for English-language sites declare `lang="en"` (or `en-GB`/`en-US`) and use `x-default`; region variants need matching hreflang pairs.

## Operational notes

- Always run the codebase scan **before** the HTTP checks: if the project is local and not yet deployed, skip the HTTP checks and mark the 🔲 as "to be verified after deploy"
- If the site is in "coming soon" or maintenance mode, also check the pages behind it (with curl on direct paths)
- For GDPR checks: do not give definitive legal opinions. Report whether the technical components are present; legal review is always 🔲
- Do not refactor or apply automatic fixes: only report, then ask the user whether they want to proceed with the fixes

**A failed check is not a passed check.** Before marking something as absent, verify that you
actually received a response:

- A `curl` that returns `000` or fails in ~1 ms is not "site down": it is DNS/local network. An unreachable host
  consumes the timeout, not a thousandth of a second
- `grep` on an empty body reports "absent" for **any** string and looks like a confirmation. Check
  `-w '%{http_code} %{size_download}'` before interpreting an absence as a fact
- When the result is surprising (a site that seems down, headers that vanish), switch to
  **DNS-over-HTTPS** (`https://dns.google/resolve?name=…`) and to an external vantage point
  (`https://r.jina.ai/https://…`) before writing it in the report

**Verify exact identifiers before recommending them.** SPF hostnames, DKIM selector names and
provider records are easy to get wrong from memory, and a wrong value in a report leads the reader to
publish broken DNS. Always resolve them with `dig` before handing them over.

**Also flag inconsistencies between internal sources.** Data that must match and does not is a real bug,
often invisible to any single check: a different VAT number between footer and privacy policy, a different address
between terms and contacts, a privacy-policy vendor list that does not match the code's dependencies.

---

## Invocation examples

```
/go-live                         → full audit of the current project
/go-live https://example.com     → audit with the specified URL
/go-live --save                  → audit + save GO-LIVE-CHECKLIST.md
```
