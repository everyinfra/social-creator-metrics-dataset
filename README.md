# Social Creator & Viral Video Metrics Dataset (TikTok & YouTube, Weekly Rolling)

> Clean cross-platform creator engagement benchmarks, view/like/comment/share ratios, and viral video metadata across TikTok & YouTube — updated weekly with live snapshots.

[![Rows](https://img.shields.io/badge/rows-379-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`379` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/social-creator-metrics-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `tiktok_creators_videos_2026_12.parquet` | 134 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/social-creator-metrics-dataset/releases/d |
| `youtube_creators_videos_2026_12.parquet` | 70 | 0.01 MB | [Download Parquet](https://github.com/everyinfra/social-creator-metrics-dataset/releases/d |
| `creator_engagement_benchmarks_2026_12.parquet` | 175 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/social-creator-metrics-dataset/releases/d |

## Top 15 Creators by Views in Current Snapshot

| Platform | Creator | Videos | Total Views | Total Likes | Like Rate % |
| --- | --- | --- | --- | --- | --- |
| youtube | marktilbury | 2 | 20,165,121.0 | 612,697.0 | 3.04% |
| tiktok | heyjimtech | 1 | 6,163,203.0 | 34,197.0 | 0.55% |
| tiktok | routinsieapp | 2 | 6,029,384.0 | 169,548.0 | 2.81% |
| tiktok | salarytransparentstreet | 1 | 5,435,243.0 | 349,296.0 | 6.43% |
| tiktok | maverickgpt | 2 | 5,143,237.0 | 271,099.0 | 5.27% |
| tiktok | xe01ze5 | 1 | 3,745,148.0 | 305,560.0 | 8.16% |
| tiktok | lindseyszn | 1 | 3,463,323.0 | 10,573.0 | 0.31% |
| tiktok | verydata | 1 | 3,173,344.0 | 296,783.0 | 9.35% |
| youtube | craig_percoco | 1 | 3,166,745.0 | 110,984.0 | 3.50% |
| tiktok | calliesaitips | 1 | 3,147,916.0 | 8,048.0 | 0.26% |
| tiktok | lilymaymusic | 1 | 3,088,912.0 | 304,290.0 | 9.85% |
| tiktok | thebeekid | 1 | 2,813,808.0 | 179,540.0 | 6.38% |
| youtube | freecodecamp | 3 | 2,664,350.0 | 60,562.0 | 2.27% |
| youtube | InternetMadeCoder | 2 | 2,388,315.0 | 89,846.0 | 3.76% |
| youtube | IBMTechnology | 4 | 2,011,576.0 | 19,233.0 | 0.96% |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/social-creator-metrics-dataset/releases/download/v2026.12/tiktok_creators_videos_2026_12.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("tiktok_creators_videos_2026_12.parquet")
```

## Schema Preview (`tiktok_creators_videos_2026_12.parquet`)

| Column | Parquet Type |
| --- | --- |
| `platform` | `VARCHAR` |
| `topic_query` | `VARCHAR` |
| `video_id` | `VARCHAR` |
| `url` | `VARCHAR` |
| `author_username` | `VARCHAR` |
| `author_name` | `VARCHAR` |
| `text` | `VARCHAR` |
| `view_count` | `BIGINT` |
| `like_count` | `BIGINT` |
| `comment_count` | `BIGINT` |
| `share_count` | `BIGINT` |
| `collect_count` | `BIGINT` |
| `duration_sec` | `BIGINT` |
| `posted_at` | `TIMESTAMP WITH TIME ZONE` |
| `captured_at_utc` | `TIMESTAMP WITH TIME ZONE` |

## Weekly Rolling Snapshots & Live API Extension

We refresh this repository on a recurring schedule via GitHub Actions. If your pipeline needs real-time or custom-filtered records beyond the static release, run `scripts/fetch_latest.py` with an [EveryInfra API key](https://everyinfra.com/?ref=g3-gh-creator-c&utm_source=github&utm_medium=dataset&utm_campaign=social-creator-metrics-dataset) (Fetch live creator profiles, video metrics, comments, transcripts, and hashtag trends across TikTok, YouTube, Instagram, and 156 platforms (1,595 APIs) from $0.50/1k records.).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including live public TikTok & YouTube creator snapshots collected via EveryInfra unified endpoints) and enriched with reproducible refresh tooling._
