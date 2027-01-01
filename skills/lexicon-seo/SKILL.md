---
name: lexicon-seo
description: Run technical SEO and AI-visibility audits through Lexicon SEO's hosted MCP server (start audits, read reports, list issues, verify page fixes, citations, content refresh drafts, and next-action drafts). Use when the user asks to audit a site, check indexing or on-page SEO issues, pull Lexicon fix steps, recheck a page, review AI citation readiness, draft title/meta/H1 refreshes, or draft next actions from a stored Lexicon audit (pages close to page one, title drafts, and link suggestions).
metadata:
  author: Lexicon SEO
  version: "1.1.0"
  homepage: https://lexiconseo.com
compatibility: Requires a paid Lexicon SEO account, network access to https://lexiconseo.com/mcp, and an MCP client connected with OAuth 2.0 or an API key.
---

# Lexicon SEO

**Words matter.** Lexicon SEO audits public sites for technical SEO and AI visibility. This skill teaches an agent how to use Lexicon’s **hosted** MCP tools. It does not run a local crawler.

Canonical docs: https://lexiconseo.com/docs/mcp/

## When to use

- User wants a Lexicon audit of a public website
- User asks what SEO issues a Lexicon report found, or how to fix a Lexicon issue code
- User wants to recheck one page after a fix (`verify_fix`)
- User asks about AI citation / answer-readiness results already stored on a report
- User wants a draft title, meta description, or H1 refresh from a finished audit
- User wants next actions from a stored Lexicon audit: pages close to page one, title drafts, or link suggestions (`get_next_actions`)

## When not to use

- User hasn't connected Lexicon / Free plan only (MCP needs a paid plan)
- User wants Google Search Console or Bing Webmaster Tools changes Lexicon cannot perform from MCP alone
- User asks to **publish** content — `refresh_page` and `get_next_actions` draft only; they do not publish
- Site-wide checks (for example robots.txt policy) via `verify_fix` — ask the user before running a new audit with `start_audit`

## Prerequisites

1. A paid Lexicon plan — https://lexiconseo.com/pricing/
2. MCP client pointed at `https://lexiconseo.com/mcp`, signed in with OAuth 2.0 or configured with an API key
3. Never print, log, or commit credentials

The agent kit also has focused skills, when installed: `lexicon-site-audit`, `lexicon-ai-readiness`, `lexicon-recheck-fixes`, and `lexicon-weekly-monitoring`.

### OpenClaw / ClawHub runtime metadata

Hermes needs flat metadata, and ClawHub expects this at metadata.openclaw.

```yaml
homepage: https://lexiconseo.com/docs/mcp/
emoji: "📗"
requires:
  env:
    - LEXICON_API_KEY
primaryEnv: LEXICON_API_KEY
envVars:
  - name: LEXICON_API_KEY
    required: true
    description: Bearer API key from the Lexicon dashboard (a paid plan). Create at https://lexiconseo.com/app/settings/
```

If Lexicon rate-limits a request, wait before retrying.

## Typical workflow

1. **`list_sites`** — see monitored and previously audited hosts for this account.
2. **`start_audit`** with `{ "url": "https://example.com" }`.
   - Uses one audit from the monthly allowance.
   - If the tool quotes credits, show the quote and only call again with `"confirm": true` after the user agrees.
3. Poll **`get_audit_status`** with `{ "id": "<audit-id>" }`, waiting between checks, until the audit is no longer running. If it takes too long, stop and give the user the audit ID.
4. **`get_report`** with `{ "id": "<audit-id>", "format": "markdown" }` (or `"json"`).
5. **`list_issues`** with `{ "report_id": "<audit-id>" }` — optional `severity`: `critical` / `warning` / `info` (or `P0` / `P1` / `P2`).
6. **`get_fix`** with `{ "issue": "<code>", "report_id": "<audit-id>" }` for steps.
7. After the user ships a fix on one URL, **`verify_fix`** with `{ "url": "...", "issue_code": "..." }` (no audit consumed). For site-wide codes, ask the user whether to run `start_audit`.
8. Optional: **`get_citations`** / **`extra_citation`** (extra cites quote price first; confirm to spend).
9. Optional: **`refresh_page`** then **`get_refresh`** for drafts (allowance / confirm; 30-day reuse per page; Business may include one section draft).
10. Optional: **`get_next_actions`** with `{ "report_id": "<audit-id>" }` for pages close to page one, title drafts, and link suggestions. This reads the stored audit only. It does not call a model, call Search Console, spend credits, or publish.

## Spending rules

- Never set `confirm: true` unless the user explicitly approved the quoted spend.
- `start_audit`, `extra_citation`, and `refresh_page` can quote credits after plan allowances.
- `get_next_actions` does not call a model, call Search Console, or spend credits. It only reads the stored audit.
- Say clearly when a call would use an audit slot or credits.

## Reporting rules

- The report **score is a Lexicon heuristic**, not a Google ranking score.
- Do not invent metrics, customer counts, rankings, or citation guarantees.
- Prefer Lexicon’s own wording from `get_report` / `get_fix` over paraphrasing that changes meaning.
- If a tool returns an error JSON, surface that error; do not invent a successful result.

## Support

- Docs: https://lexiconseo.com/docs/mcp/
- Product: https://lexiconseo.com
- Email: support@lexiconseo.com
