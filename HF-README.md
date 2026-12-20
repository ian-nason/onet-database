---
license: cc-by-4.0
license_link: https://www.onetcenter.org/license_db.html
task_categories:
  - tabular-classification
  - tabular-regression
tags:
  - onet
  - occupations
  - skills
  - work-context
  - labor
  - duckdb
pretty_name: O*NET 31.1 Occupations, Skills and Work Context
size_categories:
  - 100K<n<1M
---

# O*NET 31.1 Occupations, Skills and Work Context

Occupation titles, skill ratings and descriptions of working conditions from
O*NET release 31.1 (December 2026). Use this subset to compare the skills
occupations require and reported conditions such as standing or exposure to
disease. An element is a skill or work-condition item. Ratings describe an
occupation, element and scale, not individual workers; update months vary
within this single snapshot (selected ratings span December 2005 to August
2026). Wages, employment counts and health outcomes are not included.
Three views are provided: v_skills (essential + transferable skills with a
skill_domain column), v_work_context_means and v_work_context_percentages.
**468,883 rows across 12 tables.**

| Table | Description | Row Count | Column Count |
|---|---|---|---|
| `work_context` | Work-context scale means and separate response-category percentages; never pool scales/categories. | 305,389 | 16 |
| `job_titles` | Alternate job titles and original source codes; many titles per occupation. | 54,295 | 5 |
| `transferable_skills` | Transferable-skill importance and level ratings with uncertainty, flags and update month. | 45,500 | 15 |
| `occupation_level_metadata` | Collection modes, response rates and demographics; not population microdata. | 32,280 | 7 |
| `essential_skills` | Essential-skill importance and level ratings with uncertainty, flags and update month. | 18,200 | 15 |
| `sample_of_reported_titles` | Sample job titles reported by workers, with My Next Move display flag. | 8,189 | 4 |
| `content_model_reference` | Definitions of content-model elements, including hierarchy nodes beyond this subset. | 3,006 | 3 |
| `occupation_data` | O*NET-SOC 2019 occupation codes, titles and descriptions; one row per occupation. | 1,016 | 3 |
| `level_scale_anchors` | Illustrative descriptions for points on level scales; includes other O*NET domains. | 483 | 6 |
| `work_context_categories` | Labels keyed by element, scale and category for work-context response distributions. | 281 | 6 |
| `survey_booklet_locations` | Survey question identifiers keyed by element and scale; includes other domains. | 211 | 5 |
| `scales_reference` | Scale labels and native minimum/maximum values; no cross-scale normalization. | 33 | 4 |

## Query it remotely

```sql
INSTALL httpfs; LOAD httpfs;
ATTACH 'https://huggingface.co/datasets/Nason/onet-database/resolve/8b8964bd1f7c98c35d8500b703296bbb5aae8404/onet.duckdb' AS onet (READ_ONLY);

SELECT onet_soc_code, element_name, data_value
FROM onet.v_skills
WHERE onet_soc_code = '29-1141.00' AND scale_id = 'IM'
  AND recommend_suppress = 'N'
ORDER BY element_name LIMIT 5;
```

Or with the datapond clients: Python `pip install datapond`, R `install.packages("datapond")`.

This card is pinned to release revision `8b8964bd1f7c98c35d8500b703296bbb5aae8404`: [`onet.duckdb`](https://huggingface.co/datasets/Nason/onet-database/resolve/8b8964bd1f7c98c35d8500b703296bbb5aae8404/onet.duckdb), [`DICTIONARY.md`](https://huggingface.co/datasets/Nason/onet-database/resolve/8b8964bd1f7c98c35d8500b703296bbb5aae8404/DICTIONARY.md), [`release-manifest.json`](https://huggingface.co/datasets/Nason/onet-database/resolve/8b8964bd1f7c98c35d8500b703296bbb5aae8404/release-manifest.json).

Scales are not interchangeable (IM 1-5, LV 0-7, CX 1-5 and CT 1-3 means,
CXP/CTP category percentages); never pool data_value across scales.
recommend_suppress='Y' marks low precision and not_relevant is a separate
flag; no view drops suppressed ratings. This is one snapshot, not a panel;
update_date keeps the source MM/YYYY string. Versus 31.0, release 31.1 adds
26 alternate job titles across 21 occupations and corrects seven
content-model software-skill names/definitions; the 10 other loaded files
are byte-identical. Official release notes:
https://www.onetcenter.org/dictionary/31.1/excel/appendix_updates.html
The prior 31.0 edition remains available at the immutable revision
https://huggingface.co/datasets/Nason/onet-database/resolve/d0e84bacef02d4477423edbf7468cc3ec8fb79c2/onet.duckdb
This product uses the O*NET 31.1 Database, produced by USDOL/ETA and
developed by the National Center for O*NET Development, under CC BY 4.0
(https://www.onetcenter.org/license_db.html). Datapond modified the
representation (12 selected files, snake_case columns, typed values, views,
metadata, dictionary); no source ratings, titles, date tokens, flags or
nonblank text values were revised, rescaled, imputed or suppressed.
USDOL/ETA has not approved, endorsed or tested these modifications.
O*NET is a trademark of USDOL/ETA.
Build pipeline, researcher guide and evidence:
https://github.com/ian-nason/onet-database


# Changelog


## 2026-10-18 — Documentation refresh

- Added Python/R quick starts, table descriptions and column counts, view guidance, navigation, and clearer researcher caveats.
- Database bytes, schema, source locks and validated query results are unchanged. Catalog integration was pending at that checkpoint and was completed later on October 18.

## 2026-10-18 — Initial release

- O*NET 31.0 subset: 468,857 rows across 12 tables (89 columns) and 3 views. Artifact 11,284,480 bytes, SHA-256 `b7908bb8…85c11b`, commit `d0e84bac`.
- Every typed cell verified against an independent read of the pinned source ZIP; public immutable URL, HTTP range requests and the installed Python and R clients tested after upload.
- Registry entry opened as a draft pull request, then merged after integration review on October 18.
