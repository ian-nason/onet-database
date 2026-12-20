# Changelog

## 2026-12-20 — O*NET 31.1 refresh

- Repinned and rebuilt from the official 31.1 CSV distribution (December 2026; ZIP 16,239,249 bytes, SHA-256 `34cc8325…edb9cf`, Last-Modified 2026-12-15): 468,883 rows across 12 tables (89 columns) and 3 views. Artifact 11,546,624 bytes, SHA-256 `cf7e234f…f9cb14`, commit `59b76cfb`, published with the datapond-build 0.1.5 exact-identity release flow (data + dictionary + release-manifest commit, card pinned to it, per-file content verification).
- Changes vs 31.0 match the official [release notes](https://www.onetcenter.org/dictionary/31.1/excel/appendix_updates.html): two Related Domains linkage files added upstream (not in this subset); `job_titles` gains 26 alternate titles across 21 occupations (7 existing rows changed source codes); `content_model_reference` has 7 corrected software-skill names/definitions (2.E branch). The 10 other loaded files are byte-identical, so every rating, scale, flag and update month carries over from 31.0.
- Every typed cell verified against an independent read of the pinned 31.1 ZIP before checkpoint and after read-only reopen; 27 regression tests, the release audit and all 5 example queries pass; anonymous 16-byte range (HTTP 206) and credential-free httpfs queries verified at the immutable URL.
- The 31.0 edition remains available at revision `d0e84bac` (artifact SHA-256 `b7908bb8…85c11b`); `sources-31.0.json` is retained beside the new `sources-31.1.json`. The public datapond registry still pins the 31.0 revision; updating it is a separate registry change.


## 2026-10-18 — Documentation refresh

- Added Python/R quick starts, table descriptions and column counts, view guidance, navigation, and clearer researcher caveats.
- Database bytes, schema, source locks and validated query results are unchanged. Catalog integration was pending at that checkpoint and was completed later on October 18.

## 2026-10-18 — Initial release

- O*NET 31.0 subset: 468,857 rows across 12 tables (89 columns) and 3 views. Artifact 11,284,480 bytes, SHA-256 `b7908bb8…85c11b`, commit `d0e84bac`.
- Every typed cell verified against an independent read of the pinned source ZIP; public immutable URL, HTTP range requests and the installed Python and R clients tested after upload.
- Registry entry opened as a draft pull request, then merged after integration review on October 18.
