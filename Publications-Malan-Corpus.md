---
type: source-summary
up: "[[Home_Malan]]"
created: "2026-08-17"
timestamp: "2026-08-17T02:21:06-04:00"
---

# Publications — Malan Syndrome Corpus

Summary of the raw literature corpus at `raw sources/publications_malan.json`: 97 publication records assembled for building this wiki.

## What it is

A structured JSON array of 97 publication records tagged to Malan syndrome, each carrying: title, authors, publication year, journal/source, abstract, DOI, PubMed ID, Web of Science ID, Google Scholar ID, citation count, keywords, document types (per WoS/PubMed/Google Scholar taxonomies), disease tags, a multi-source provenance record, a review/exclusion flag pair, an LLM-generated `claude_enrichment` annotation (venue type, publication type, peer-review inference), and a large `raw_data` blob per record (the unprocessed source-API payload).

## Provenance

Records were gathered from three bibliographic sources and de-duplicated/cross-matched by an `overlap_category` field:

| Source | Records containing it |
|---|---|
| Google Scholar | 81 |
| Web of Science | 71 |
| PubMed | 61 |

| Overlap category | Count |
|---|---|
| Matched (found in ≥2 sources, reconciled) | 46 |
| Google Scholar only | 22 |
| WoS + Google Scholar | 11 |
| WoS + PubMed | 11 |
| Web of Science only | 3 |
| PubMed + Google Scholar | 2 |
| PubMed only | 2 |

All 97 records are marked `corpus_excluded: false` and `needs_review: false` — the corpus as delivered is fully vetted, none flagged for exclusion or manual review.

## Coverage

Disease tags: `Malan syndrome` on all 97 records; `CACNA1A` co-tagged on 7 (records describing contiguous 19p13.2 deletions that span both NFIX and CACNA1A — see [Overgrowth Syndromes: Differential Diagnosis](Overgrowth-Syndromes-Differential-Diagnosis)).

Publication years span 1967–2026, heavily weighted toward recent work: only 12 records predate 2010 (the year Malan syndrome was first described — see [Malan Syndrome](Malan-Syndrome)), then a steady trickle through the 2010s, jumping to 14 records each in 2024 and 2025.

The single most-cited record (115 citations) is not about Malan syndrome directly — it is the SETD2 overgrowth paper, included because SETD2-related overgrowth is a Malan-syndrome mimic in the differential-diagnosis literature (see [Overgrowth Syndromes: Differential Diagnosis](Overgrowth-Syndromes-Differential-Diagnosis)).

## First ingest scope

This first ingest (2026-08-17) selected a working subset of the corpus for detailed synthesis rather than a per-record page for all 97 entries — see [Key Publications — Malan Syndrome](Key-Publications-Malan-Syndrome) for the capsule summaries that seeded [Malan Syndrome](Malan-Syndrome), [NFIX](NFIX), [Marshall-Smith Syndrome](Marshall-Smith-Syndrome), and [Overgrowth Syndromes: Differential Diagnosis](Overgrowth-Syndromes-Differential-Diagnosis). The remaining records are unmined; a follow-up ingest can walk the corpus chronologically or by citation count to expand coverage (e.g., the genotype-phenotype and natural-history literature from 2019–2025 is only lightly represented so far).

See also: [Home](Home_Malan) · [Index](index_Malan) · [Key Publications — Malan Syndrome](Key-Publications-Malan-Syndrome) · [Malan Syndrome](Malan-Syndrome)
