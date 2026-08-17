---
type: index
up: "[[Home_Malan]]"
timestamp: "2026-08-17T02:21:10-04:00"
---

# Log — Malan

Chronological record of wiki activity.

## [2026-08-17] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-17] ingest | First ingest from publications_malan.json
- by: Mahajabin Mostafa via claude-code
- Read `raw sources/publications_malan.json` (97-record Malan syndrome publication corpus) and pulled full text on 10 key records (GeneReviews chapter, original 2010 description, 2018 delineation paper, NFIB differential-diagnosis paper, SETD2/DNMT3A overgrowth literature)
- Created 6 pages: [Publications — Malan Syndrome Corpus](Publications-Malan-Corpus) (source-summary), [Key Publications — Malan Syndrome](Key-Publications-Malan-Syndrome) (source-summary), [Malan Syndrome](Malan-Syndrome) (entity, mondo: MONDO:0013885), [NFIX](NFIX) (entity), [Marshall-Smith Syndrome](Marshall-Smith-Syndrome) (entity), [Overgrowth Syndromes: Differential Diagnosis](Overgrowth-Syndromes-Differential-Diagnosis) (concept)
- Added a Clinical & Genetics and a Literature category to `Home_Malan.md` and cataloged all 6 pages in `index_Malan.md`
- 91 of 97 corpus records remain unmined for a future ingest pass (see the corpus page's "First ingest scope" section)

## [2026-08-17] update | Migrated timestamp field from modified: to OKF-conformant timestamp:
- by: Mahajabin Mostafa via claude-code
- `modified:` (never actually used on any page) replaced with `timestamp:`, matching Google Cloud's Open Knowledge Format (OKF) spec; `created:` is unchanged everywhere
- Backfilled `timestamp:` on all 11 existing pages using each file's real last-commit datetime (`git log -1 --format=%aI`), not today's date
- Updated `SCHEMA_Malan.md`: added `timestamp:` to Required Fields, replaced the `modified:` documentation with the `timestamp:` OKF description, updated the Ingest checklist
- Corresponding pipeline changes (`scripts/kg/local-context.jsonld`, `wiki/init-wiki.sh`) live in the main repo, not this wiki sub-repo
- Verified via `./scripts/kg/build-graph.sh --wiki wiki/Malan.wiki --stats`: every page now emits a `dcterms:date`-typed `xsd:dateTime` value in `graph.ttl`, and `modified` no longer appears anywhere in the build output
