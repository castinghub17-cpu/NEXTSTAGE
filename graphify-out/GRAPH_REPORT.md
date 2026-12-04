# Graph Report - NEXTSTAGE  (2026-12-04)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 43 nodes · 61 edges · 7 communities (3 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 44,771 input · 109 output

## Graph Freshness
- Built from commit: `2d7ec24f`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Admin API & CSV Export
- Frontend UI Helpers
- SQLite Import Runner
- Content Row Extraction & Upload
- Batch Insert Utilities
- Supabase Client Config

## God Nodes (most connected - your core abstractions)
1. `route()` - 11 edges
2. `uploadFile()` - 6 edges
3. `supabase_insert()` - 5 edges
4. `main()` - 4 edges
5. `downloadCSV()` - 3 edges
6. `fakeResp()` - 3 edges
7. `extractBlogRow()` - 3 edges
8. `extractStoryRow()` - 3 edges
9. `extractTalentRow()` - 3 edges
10. `extractTestimonialRow()` - 3 edges

## Surprising Connections (you probably didn't know these)
- `route()` --calls--> `extractBlogRow()`  [EXTRACTED]
  admin/supabase-admin.js → admin/supabase-admin.js  _Bridges community 0 → community 4_
- `supabase_insert()` --calls--> `time`  [EXTRACTED]
  import-to-supabase.py →   _Bridges community 5 → community 3_

## Import Cycles
- None detected.

## Communities (7 total, 4 thin omitted)

### Community 0 - "Admin API & CSV Export"
Cohesion: 0.46
Nodes (6): downloadCSV(), fakeResp(), isAdmin(), route(), toCSV(), toEmail()

### Community 4 - "Content Row Extraction & Upload"
Cohesion: 0.40
Nodes (5): extractBlogRow(), extractStoryRow(), extractTalentRow(), extractTestimonialRow(), uploadFile()

### Community 5 - "Batch Insert Utilities"
Cohesion: 0.50
Nodes (3): filter_cols(), main(), supabase_insert()

## Knowledge Gaps
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `route()` connect `Admin API & CSV Export` to `Content Row Extraction & Upload`?**
  _High betweenness centrality (0.022) - this node is a cross-community bridge._
- **Why does `supabase_insert()` connect `Batch Insert Utilities` to `Supabase JSON Import Script`, `SQLite Import Runner`?**
  _High betweenness centrality (0.018) - this node is a cross-community bridge._