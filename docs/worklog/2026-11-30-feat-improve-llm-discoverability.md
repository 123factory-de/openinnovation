---
title: "feat: improve LLM discoverability"
date: 2026-11-30
branch: feat/improve-llm-discoverability
request-source: "Claude Code session, 2026-11-30"
---

## Request

Make the open innovation directory easier for LLMs and AI agents to discover and read accurately, following the LLM-discoverability work already done in the sibling funding database repository: `llms.txt`, `llms-full.txt`, per-program Markdown, JSON-LD structured data, a machine-readable JSON feed, and discovery hints that point to all of them.

## Changes

1. **`/llms.txt`** (`layouts/index.llms.txt`, new `llms` home output format): site summary, data rules (official sources, deadline/status semantics, PitchBook taxonomy, language versions), links to the data files, open programs (soonest deadline first, then rolling programs by title) with company, state and summary, the catalog page, and closed programs under `## Optional` (llmstxt.org convention). Generated per language (`/llms.txt`, `/ko/llms.txt`), each linking to the other. It overrides the Blowfish theme's built-in link-only `llms.txt` template.
2. **Per-program Markdown** (`/programs/<slug>/index.md`, `/ko/programs/<slug>/index.md`): new `markdown` output format, enabled only for program pages via `cascade` in `content/programs/_index.md` and `_index.ko.md`. Contains key facts (company, state, deadline, eligibility, industry, verticals, official page, last updated), the body, and a reference note, without site chrome. Root-relative links are made absolute. The theme already advertises it on each HTML page with `<link rel="alternate" type="text/markdown">`.
3. **`/llms-full.txt`** (`layouts/index.llmsfull.txt`): all programs in one Markdown file per language. Open programs include the full body; closed programs include key facts only (about 155 KB EN, 170 KB KO).
4. **JSON-LD** (`layouts/partials/schema.html`, overriding the theme partial that marked every page as an `Article` by a `Person`): the home page describes WebSite, Organization (123 Factory GmbH) and a Dataset whose distributions are the JSON feed, `llms.txt` and `llms-full.txt`. Program pages describe a WebPage about a `Service` (provider = `company`, audience = `eligibility`, category = `industry`, keywords = `verticals`, url = `externalUrl`). schema.org has no application-deadline property, so the open/closed state and deadline are carried in the description. Other pages (catalog, taxonomies) are `CollectionPage`.
5. **JSON feed** (`/programs/index.json`, `/ko/programs/index.json`, `layouts/programs/list.json`, new `JSON` section output): every program with slug, URLs (page, Markdown, official), title, company, summary, raw `status`, `deadline`, computed `closed`/`state`, eligibility, industry, verticals, `date` and `lastmod`, plus top-level `generated`, `language`, `count` and a `docs` link to `llms.txt`. Missing values are `""`/`[]` so every record has the same shape. The existing `/index.json` (Blowfish search index) is unchanged.
6. **Discovery**: `layouts/robots.txt` keeps the previous rules and sitemap and adds comments pointing to `llms.txt`, `llms-full.txt`, the JSON feed and per-page Markdown. The home page head links the JSON feed (`rel="alternate"`) and `llms.txt` (`rel="help"`) via the theme's `extend-head-uncached.html` hook.

Open/closed state is computed in one shared partial (`layouts/partials/programs/state.html`) that mirrors the HTML badges: `deadline` wins over `status`, and an undated program is closed only when its status is "closed"/"종료". All LLM outputs, the feed and JSON-LD use it, so they never disagree. Because the site is static, the state is as of build time; `llms.txt` and the feed say so explicitly.

UI strings for the new outputs live in `i18n/en.toml` and `i18n/ko.toml` (`llms_*` keys).

Not changed (noted for follow-up): `static/robots.txt` is shadowed by the rendered robots.txt (`enableRobotsTXT = true`) and was already unused before this change; it can be removed separately. Unlike the funding database, this site has no about page, so there is no human-facing section describing the machine-readable files yet.

## Verification

- `hugo --gc --minify` builds without errors or warnings.
- Outputs exist for both languages: `llms.txt`, `llms-full.txt`, `programs/index.json`, and 260 `programs/*/index.md` files (130 per language).
- All 274 JSON-LD blocks parse as valid JSON.
- Both JSON feeds parse, `count` is 130, every record has a non-empty `markdown_url`, and all records share the same key set.
- Every HTML page that existed before is byte-identical to the previous build once JSON-LD and the new `<link>` tags are excluded.
- Heading levels are correct: H1 title and H2 sections in per-page Markdown; H1 file title, H2 programs and H3 sections in `llms-full.txt`.
- `python3 scripts/check_programs.py` passes (260 program files) and `gitleaks` finds no leaks.
