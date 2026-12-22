---
name: ai-crawler-robots-fix
description: "Audit and fix robots.txt directives for traditional search engines, AI search bots, and AI training tokens using RFC 9309 syntax rules and vendor-verified caveats."
license: MIT
homepage: https://aeorank.app
metadata:
  version: "2.3.0"
  author: "AEORank Engineering"
---

# AI Crawler `robots.txt` Audit & Fix

Separate **search indexing & live retrieval** from **model training** before writing `robots.txt` rules. Use **RFC 9309** strictly for `robots.txt` syntax, group matching, and path precedence (RFC 9309 does **not** define Search vs. Training categories).

## 1. Verified Bot & Token Inventory

### Traditional Search Crawlers (3 tokens)
- `Googlebot`
- `Bingbot`
- `Applebot`

### AI Search Crawlers & User-Triggered Fetchers (7 tokens)
- `OAI-SearchBot`
- `ChatGPT-User`
- `PerplexityBot`
- `Claude-SearchBot`
- `DuckAssistBot`
- `Meta-WebIndexer`
- `MistralAI-User`

### AI Training & Grounding Control Tokens (7 tokens)
- `GPTBot`
- `ClaudeBot`
- `Google-Extended`
- `Applebot-Extended`
- `CCBot`
- `Bytespider`
- `meta-externalagent`

## 2. Three Mandatory Vendor Caveats
1. **Control Tokens vs. Crawlers:** `Google-Extended` and `Applebot-Extended` are **`robots.txt` control tokens**, not standalone User-Agent crawlers. Blocking them controls optional AI training/grounding usage rather than separate crawl traffic.
2. **User-Triggered Fetchers (`*-User`):** User-initiated fetchers (such as `ChatGPT-User` or `MistralAI-User`) fetch pages on behalf of a live user request; vendor documentation notes that `robots.txt` rules may not always apply to user-triggered fetches.
3. **CDN / WAF IP Verification:** Testing with a spoofed `User-Agent` string from your own IP address can produce false positives or false negatives. Confirm real blocks in CDN bot settings, firewall events, or verified server logs before changing rules.

## 3. Safe Editing Rules (RFC 9309 Syntax & Precedence)
1. Remember that a specific `User-agent:` group **overrides** the wildcard `User-agent: *` group completely for that bot; repeat required `Disallow:` paths (e.g., `/api/`, `/dashboard`) inside any explicit group you add.
2. Place `Disallow:` rules cleanly before `Allow: /` inside the same group for human readability, and keep `Sitemap: https://<domain>/sitemap.xml` pointing to the canonical sitemap.
3. Never promise ranking gains from `/llms.txt`; treat `/llms.txt` strictly as a concise optional index for external AI tools and agents.
4. Keep edits minimal and ask the user before committing `robots.txt` changes to production.

<!-- END SKILL v2.3.0 -->
