# China Listed Company Operating Filings Dataset (A+H Shares, 2001–2026)

> Structured table cells, operating metrics, and filing metadata extracted from 135,000+ CNINFO listed-company announcements — packaged in ZSTD Parquet with EV/New-Energy & AI/Semiconductor sector slices.

[![Rows](https://img.shields.io/badge/rows-4,019,976-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`4,019,976` total rows, `55.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/china-listed-company-filings/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `cninfo_operating_cells_full.parquet` | 2,847,209 | 38.53 MB | [Download Parquet](https://github.com/open-data-benchmarks/china-listed-company-filin |
| `cninfo_recent_2024_2026.parquet` | 731,808 | 9.58 MB | [Download Parquet](https://github.com/open-data-benchmarks/china-listed-company-filin |
| `cninfo_ev_new_energy_slice.parquet` | 275,743 | 2.43 MB | [Download Parquet](https://github.com/open-data-benchmarks/china-listed-company-filin |
| `cninfo_ai_semiconductor_slice.parquet` | 28,902 | 0.49 MB | [Download Parquet](https://github.com/open-data-benchmarks/china-listed-company-filin |
| `cninfo_announcements_index.parquet` | 136,314 | 4.36 MB | [Download Parquet](https://github.com/open-data-benchmarks/china-listed-company-filin |

## Top 15 Companies by Extracted Operating Table Cells

| Stock Code | Company | Extracted Cells | Earliest Filing | Latest Filing |
| --- | --- | --- | --- | --- |
| 601155 | 新城控股 | 43,701 | 2016-01-06 | 2026-12-11 |
| 600115 | 东方航空 | 39,935 | 2016-02-26 | 2026-11-17 |
| 01030 | 新城发展控股 | 34,003 | 2016-07-05 | 2026-07-10 |
| 600029 | 南方航空 | 30,172 | 2016-02-23 | 2026-11-17 |
| 601238 | 广汽集团 | 28,806 | 2013-03-13 | 2026-12-05 |
| 601111 | 中国国航 | 27,904 | 2016-02-19 | 2026-11-17 |
| 600221 | 海航控股 | 27,879 | 2016-07-22 | 2026-11-14 |
| 600795 | 国电电力 | 27,786 | 2006-07-05 | 2023-10-17 |
| 600011 | 华能国际 | 25,806 | 2006-07-11 | 2026-10-15 |
| 02238 | 广汽集团 | 25,132 | 2013-03-13 | 2026-12-04 |
| 600166 | 福田汽车 | 24,425 | 2011-12-16 | 2026-12-08 |
| 601633 | 长城汽车 | 22,001 | 2012-01-14 | 2026-12-02 |
| 600104 | 上汽集团 | 20,513 | 2009-11-10 | 2026-12-02 |
| 600886 | 国投电力 | 20,467 | 2006-07-13 | 2026-10-20 |
| 601021 | 春秋航空 | 20,069 | 2016-02-19 | 2026-11-14 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/china-listed-company-filings/releases/download/v2026.12/cninfo_operating_cells_full.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("cninfo_operating_cells_full.parquet")
```

## Schema Preview (`cninfo_operating_cells_full.parquet`)

| Column | Parquet Type |
| --- | --- |
| `announcement_id` | `BIGINT` |
| `sec_code` | `VARCHAR` |
| `sec_name` | `VARCHAR` |
| `publish_date` | `DATE` |
| `title` | `VARCHAR` |
| `pdf_url` | `VARCHAR` |
| `page` | `BIGINT` |
| `table_index` | `BIGINT` |
| `section` | `VARCHAR` |
| `unit_note` | `VARCHAR` |
| `row_index` | `BIGINT` |
| `col_index` | `BIGINT` |
| `row_label` | `VARCHAR` |
| `col_label` | `VARCHAR` |
| `value_raw` | `VARCHAR` |
| `value_number` | `VARCHAR` |
| `direction` | `VARCHAR` |
| `unit` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-cninfo-d&utm_source=github&utm_medium=dataset&utm_campaign=china-listed-company-filings) for structured `china-finance` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/cninfo-operating-filings and public CNINFO disclosures) and enriched with reproducible refresh tooling._
