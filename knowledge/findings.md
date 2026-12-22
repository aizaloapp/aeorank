# Aggregate Findings From 136 Audited Domains (Anonymized)

> **Snapshot:** `2026-12-08 01:37:34 UTC` · **Total scans processed:** `182` (latest scan selected per domain)  
> **Sample reconciliation:** **`136` unique domains** = **`127` reachable `HTTP 200`** + **`8` blocked / non-200** + **`1` in progress** (`127 + 8 + 1 = 136`).  
> **Sample bias disclosure:** This is a **self-selected inbound cohort** (websites actively seeking SEO/GEO diagnostics, skewed toward sites with technical gaps and including `5` first-party domains). Treat these rates as practical triage observations, **not** as a representative web-wide benchmark. Small subgroups (`n < 5`) are intentionally omitted to prevent re-identification.

---

## Table A — Core Technical SEO, Trust & Structural Findings (`N = 127` reachable domains)

Each row reports one independent public rule from [`rules-index.json`](../rules-index.json) (no combined "A or B" rows).

| Public Rule | Observed Finding | Count | Share (`N = 127`) |
| :--- | :--- | :---: | :---: |
| `AEO-054` | Missing baseline HTTP security headers | 90/127 | **70.9%** |
| `AEO-037` | Images missing explicit width and height attributes | 79/127 | **62.2%** |
| `AEO-053` | Missing Strict-Transport-Security (HSTS) header | 70/127 | **55.1%** |
| `AEO-036` | Images missing descriptive alt text | 66/127 | **52.0%** |
| `AEO-052` | Sub-sections too brief for standalone AI passage citation | 61/127 | **48.0%** |
| `AEO-031` | Heading hierarchy skips levels (e.g. H1 directly to H3) | 54/127 | **42.5%** |
| `AEO-057` | Slow server Time to First Byte (TTFB) | 46/127 | **36.2%** |
| `AEO-029` | Page missing a primary H1 heading | 34/127 | **26.8%** |
| `AEO-044` | Missing Open Graph social preview tags | 34/127 | **26.8%** |
| `AEO-050` | Existing entity schema missing external `sameAs` verification links | 27/127 | **21.3%** |
| `AEO-039` | Homepage has no JSON-LD structured data | 26/127 | **20.5%** |
| `AEO-028` | Meta description outside recommended length band | 26/127 | **20.5%** |
| `AEO-043` | Deprecated or restricted rich-result schema usage (e.g. FAQPage/HowTo) | 23/127 | **18.1%** |

### Reconciliation Note on `sameAs` Verification Links (`N = 127`)
To keep schema observations consistent across rows:
- **`61/127` (48.0%)** had **zero** external `sameAs` links detected on the homepage:
  - **`26`** had no JSON-LD structured data at all (`AEO-039`).
  - **`27`** had eligible entity JSON-LD and triggered `AEO-050`.
  - **`8`** had JSON-LD types that do not trigger the primary entity `sameAs` rule.
  - Check sum: `26 + 27 + 8 = 61`.

---

## Table B — Optional Agentic Web Signals (`N = 127` reachable domains)

> **Important distinction:** These files and manifests are **optional Agentic Web / external AI discovery signals**. They are **not** Google Search ranking requirements; standard websites without public APIs or autonomous agent workflows do not need `agent-card.json` or `api-catalog` to rank in organic search.

| Public Signal | Optional Signal Not Detected | Count | Share (`N = 127`) |
| :--- | :--- | :---: | :---: |
| `AG-03` | No Agent / MCP discovery manifest (`/.well-known/agent-card.json`) | 122/127 | **96.1%** |
| `AG-02` / `AEO-049` | No RFC 9727 `/.well-known/api-catalog` returning `application/linkset+json` | 121/127 | **95.3%** |
| `AG-01` / `AEO-047` | No root `/llms.txt` AI context index | 83/127 | **65.4%** |

---

## Table C — AI Visibility Cohort: Identity vs. Discovery Gap (`N = 73`)

All **`73/73`** domains in this cohort are a strict subset of the `127` reachable `HTTP 200` domains above.

| Query Tier | Observation | Count | Share (`N = 73`) |
| :--- | :--- | :---: | :---: |
| **Tier 1 (Branded Identity)** | Brand recognized in AI answers | 60/73 | **82.2%** |
| **Tier 1 (Branded Identity)** | Official domain cited as a source | 58/73 | **79.5%** |
| **Tier 1 (Branded Identity)** | Official domain not yet cited | 15/73 | **20.5%** |
| **Tier 2 (Unbranded Discovery)** | Zero brand mentions on buyer-intent prompts | 61/73 | **83.6%** |
| **Tier 2 (Unbranded Discovery)** | Cited without naming brand (*Cited-but-not-Named*) | 0/73 | **0.0%** |

> **Methodological note:** The *Cited-but-not-Named* distinction references the MIT-licensed project `wespreadjam/openaeo`. A `0/73` count in this snapshot may reflect the scope of the automated extraction pipeline rather than proving the phenomenon never occurs.

---

## What Typically Moves Fast vs. Slow
- **Usually moves faster after clean deployment:** fixing broken `robots.txt` blocks for search crawlers, correcting contradictory pricing/product facts across pages, rendering key content in initial HTML instead of client-only shells, and adding clear answer-first openings.
- **Usually requires sustained authority & time:** earning inclusion on third-party comparison pages and independent discussions, building verified `sameAs` entity signals, and breaking into competitive unbranded discovery prompts.
