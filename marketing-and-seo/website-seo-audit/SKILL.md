---
name: website-seo-audit
description: Audit a website's search indexing state — HTTP, robots.txt, sitemap, canonical, hreflang, meta tags, JSON-LD, performance, and Search Console/Bing status — and report blocking issues with fixes. Use when the user asks to check or fix why a site is not indexed; use seo-optimization to improve on-page elements after the audit.
license: MIT
metadata:
  author: awesome-ai-agent-skills
  version: 1.0.0
  source: imerioSp/openbot-scripts (Apache-2.0)
---
# Website SEO Audit
Produce a prioritized report of what blocks indexing or organic growth, with a concrete fix and estimated impact for each finding. No raw checklist: every item is executed and verified against the actual site.
## Required Inputs
- Base URL of the site (required; blocks work if missing).
- Optional: target language(s), target country/engine, and main keywords. Missing optional inputs permit documented assumptions, stated once in the report.
## Output Contract
- A table `area | check | result | impact | fix | priority` (priority: blocking / high / medium / low), max 10 rows, worst first.
- Every `result` is measured with a command or tool response, not deduced. If a check cannot be executed, say so instead of inventing a value.
- Completion: each blocking issue has an unambiguous, actionable fix.
## Workflow
1. **Inspect context.** Confirm the base URL, served languages, and whether a mobile variant exists. Establish constraints (no changes to the site; audit only).
2. **Plan the work.** Run read-only checks first (HTTP, headers, robots.txt, sitemap.xml), then meta/content parsing, then performance, then Search Console / Bing status if connectors exist.
3. **Execute incrementally.** Cover: HTTP (200 on main pages, real 404s, one redirect to https and canonical domain, compression); indexing (robots.txt allows bots and has a `Sitemap:` line; sitemap.xml valid with lastmod and hreflang; self-referencing canonical per URL; balanced hreflang with `x-default`; meta robots); meta and content (distinct title ≈55 chars and description ≈155 chars, single H1, image alt text, text present without JS); structured data (parseable JSON-LD, relevant types, `inLanguage`); social (Open Graph and Twitter Card with canonical URL); performance (Lighthouse audit JSON, reading individual audits, not only the score); Search Console and Bing (property verified, sitemap registered, main URL status such as "Crawled – currently not indexed"); multilingual correctness (per-language title/description/H1, correct `html lang`, canonical and hreflang consistent with the URL actually served).
4. **Verify the result.** Re-check each reported row against its raw evidence (status codes, parsed files, API responses). No claim about indexing, ranking or traffic without confirmation from Search Console, Bing, or a measured crawl.
5. **Report clearly.** Summarize outcomes, evidence, limitations, and next actions for the fix owner.
## Safety and Permissions
- Start with read-only inspection; this skill performs no writes to the audited site.
- Search Console / Bing checks require authorized connectors with explicit access; submit sitemaps or URLs only with user authorization.
- For legal, medical, or financial sites, flag that compliance review of claims may be required.
- Preserve a record of raw outputs for verification.
## Verification
- Every row cites the command or tool response that produced it.
- Cross-check at least three rows independently (e.g. HTTP status from a direct request, sitemap entry from parsed XML, canonical from parsed HTML).
- Record failures honestly and distinguish verified facts from assumptions.
## Failure Handling
- Missing tools (e.g. no Lighthouse installed): report the check as "not executed" with the reason, and use the best available fallback (e.g. curl timing metrics).
- Malformed inputs (unreachable URL, wrong domain): stop with a precise blocker, do not audit a guessed domain.
- Partial results (site blocks some checks): report what was verified and what was not; never fill gaps with invented values.
## Example
**Request:** "Why is example.com not appearing on Google?"
**Expected result:** A 10-row prioritized audit table for example.com; e.g. `indexing | sitemap.xml | not reachable (404) | blocking | publish a valid sitemap and add a robots.txt Sitemap line | blocking`, each row backed by the measured response, plus next actions (submit sitemap to Search Console).
## Optional Resources
- The full open-source version of this skill, with 6-language variants and companion CLI scripts, is at https://github.com/imerioSp/openbot-scripts (Apache-2.0).
