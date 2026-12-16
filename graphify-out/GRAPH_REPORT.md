# Graph Report - portofoglio-  (2026-12-16)

## Corpus Check
- 15 files · ~24,952 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 37 file(s) not represented in the graph (top: .csv 35, (none) 2)
- WARNING: 37 of 80 files seen (46%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 193 nodes · 278 edges · 15 communities (11 shown, 4 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 11 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `db1b31c9`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- design_system.py
- core.py
- DesignSystemGenerator
- BM25
- UI/UX Pro Max - Design Intelligence
- test_core.py
- Pre-Delivery Checklist (canonical — the only one)
- Quick Reference
- Hermann Barbershop — Sito web
- detect_domain
- INDUSTRIAL 14 — Sito web
- _generate_intelligent_overrides
- verify-http.sh
- .mcp.json

## God Nodes (most connected - your core abstractions)
1. `search()` - 15 edges
2. `DesignSystemGenerator` - 15 edges
3. `BM25` - 13 edges
4. `generate_design_system()` - 11 edges
5. `Quick Reference` - 11 edges
6. `UI/UX Pro Max - Design Intelligence` - 10 edges
7. `detect_domain()` - 9 edges
8. `search_stack()` - 7 edges
9. `format_ascii_box()` - 7 edges
10. `persist_design_system()` - 7 edges

## Surprising Connections (you probably didn't know these)
- `TestTokenizer` --uses--> `BM25`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_core.py → .claude/skills/ui-ux-pro-max/scripts/core.py
- `_generate_intelligent_overrides()` --calls--> `search()`  [EXTRACTED]
  .claude/skills/ui-ux-pro-max/scripts/design_system.py → .claude/skills/ui-ux-pro-max/scripts/core.py
- `TestReasoningMatch` --uses--> `DesignSystemGenerator`  [INFERRED]
  .claude/skills/ui-ux-pro-max/scripts/tests/test_core.py → .claude/skills/ui-ux-pro-max/scripts/design_system.py

## Import Cycles
- None detected.

## Communities (15 total, 4 thin omitted)

### Community 0 - "design_system.py"
Cohesion: 0.10
Nodes (9): ansi_ljust(), format_ascii_box(), hex_to_ansi(), safe_slug(), section_header(), format_output(), _check_file(), main() (+1 more)

### Community 1 - "core.py"
Cohesion: 0.12
Nodes (9): _domain_keywords(), _get_bm25(), _load_csv(), _load_product_keywords(), search(), _search_csv(), search_stack(), _suggest_terms() (+1 more)

### Community 2 - "DesignSystemGenerator"
Cohesion: 0.13
Nodes (3): DesignSystemGenerator, _resolve_dial(), TestReasoningMatch

### Community 3 - "BM25"
Cohesion: 0.18
Nodes (3): BM25, _normalize(), TestTokenizer

### Community 4 - "UI/UX Pro Max - Design Intelligence"
Cohesion: 0.12
Nodes (16): Before Delivering App UI, Example Workflow, If a search returns 0 results, Output Formats, Rule Categories by Priority, Running the search tool, Step 1: Analyze User Requirements, Step 2: Generate Design System (REQUIRED for new pages/projects) (+8 more)

### Community 5 - "test_core.py"
Cohesion: 0.15
Nodes (5): format_markdown(), format_master_md(), generate_design_system(), persist_design_system(), TestPersistence

### Community 6 - "Pre-Delivery Checklist (canonical — the only one)"
Cohesion: 0.15
Nodes (12): Accessibility, Common Rules for Professional UI + Pre-Delivery Checklist, Icons & Visual Elements, Interaction, Interaction (App), Layout, Layout & Spacing, Light/Dark Mode (+4 more)

### Community 7 - "Quick Reference"
Cohesion: 0.15
Nodes (12): 10. Charts & Data (LOW), 1. Accessibility (CRITICAL), 2. Touch & Interaction (CRITICAL), 3. Performance (HIGH), 4. Style Selection (HIGH), 5. Layout & Responsive (HIGH), 6. Typography & Color (MEDIUM), 7. Animation (MEDIUM) (+4 more)

### Community 8 - "Hermann Barbershop — Sito web"
Cohesion: 0.20
Nodes (9): Checklist di messa online, Come pubblicarlo online, Come si apre, ⚠️ DA COMPLETARE con i dati reali del salone, Hermann Barbershop — Sito web, Immagini, Opzione 1 — Netlify (consigliata, gratis anche con repo privato), Opzione 2 — GitHub Pages (gratis se il repo è pubblico) (+1 more)

### Community 10 - "INDUSTRIAL 14 — Sito web"
Cohesion: 0.29
Nodes (6): Come si apre, ⚠️ DA COMPLETARE (segnaposto nel file), Dati reali già inseriti, Immagini, INDUSTRIAL 14 — Sito web, Struttura (multi-pagina)

### Community 11 - "_generate_intelligent_overrides"
Cohesion: 0.33
Nodes (3): _detect_page_type(), format_page_override_md(), _generate_intelligent_overrides()

## Knowledge Gaps
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `DesignSystemGenerator` connect `DesignSystemGenerator` to `design_system.py`, `test_core.py`?**
  _High betweenness centrality (0.079) - this node is a cross-community bridge._
- **Should `design_system.py` be split into smaller, more focused modules?**
  _Cohesion score 0.10114942528735632 - nodes in this community are weakly interconnected._
- **Why does `BM25` connect `BM25` to `core.py`, `test_core.py`?**
  _High betweenness centrality (0.069) - this node is a cross-community bridge._
- **Should `core.py` be split into smaller, more focused modules?**
  _Cohesion score 0.12 - nodes in this community are weakly interconnected._
- **Why does `search()` connect `core.py` to `design_system.py`, `DesignSystemGenerator`, `test_core.py`, `detect_domain`, `_generate_intelligent_overrides`?**
  _High betweenness centrality (0.060) - this node is a cross-community bridge._
- **Should `DesignSystemGenerator` be split into smaller, more focused modules?**
  _Cohesion score 0.1341991341991342 - nodes in this community are weakly interconnected._
- **Should `UI/UX Pro Max - Design Intelligence` be split into smaller, more focused modules?**
  _Cohesion score 0.11764705882352941 - nodes in this community are weakly interconnected._