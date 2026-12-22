---
name: entity-sameas-builder
description: "Design clean JSON-LD @graph entity markup, VideoObject clip markup, brand-pure sameAs links, and answer-first opening sections for SEO and AI citations."
license: MIT
homepage: https://aeorank.app
metadata:
  version: "2.3.0"
  author: "AEORank Engineering"
---

# Entity, Schema `@graph` & `sameAs` Builder

Establish unambiguous entity identity across search engines and AI systems using valid structured data and clear opening copy.

## 1. Core `@graph` JSON-LD Structure
- Link primary nodes with stable `@id` anchors (for example `https://example.com/#organization` and `https://example.com/#website`).
- Choose accurate Schema.org types: `Organization` (or `Person`), `WebSite`, `Service` / `SoftwareApplication`, and `Article` / `TechArticle` where applicable. Avoid `LocalBusiness` unless the business operates a physical location serving local visitors.
- Keep visible page copy consistent with structured data (names, pricing, contact details, authorship).

## 2. `sameAs` Hygiene (Knowledge Graph Purity)
- Include only **official, brand-owned, live profiles and authoritative records** (official social profiles, GitHub org, package registries, Wikidata, DOI records, verified software directories).
- **Do not mix personal accounts** into an `Organization`'s `sameAs` array; link founders via `founder` or `Person` entities instead.
- Check every candidate URL returns a valid live profile (or note WAF challenge pages explicitly rather than guessing).

## 3. Video Structured Data Rules
- Use `VideoObject` with core required metadata (`name`, `description`, `thumbnailUrl`, `uploadDate`) and optional `hasPart` (`Clip`) chapters hosted on the page.
- Do **not** declare `potentialAction: SeekToAction` pointing `urlTemplate` to an external video host domain (such as `youtube.com`).

## 4. Answer-First Opening Copy
- Right below `<h1>`, open with a direct 1-2 sentence definition stating **Who** operates the site, **What** it provides, and **Whom/Where** it serves.
- Under each `<h2>`, answer the section question directly in the opening sentences before expanding with examples, tables, or caveats.
- Cite primary standards and verifiable sources; avoid unverifiable promotional claims.

<!-- END SKILL v2.3.0 -->
