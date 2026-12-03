# CSV vs Parquet on Object Storage

A reproducible benchmark that compares **CSV** and **Apache Parquet** for big-data workloads on three object storage backends: **MinIO** (local, Docker), **Azure Blob Storage** and **AWS S3**.

Course project for *Cloud Computing and Big Data*, University of Neuchâtel (spring 2026), built in collaboration with Salsabil Mtiraoui.

**Stack:** Python · PyArrow · pandas · boto3 · Azure Storage SDK · Docker · MinIO · Jupyter

---

## Key results

Measured on a synthetic financial-transactions dataset with 5M, 25M and 100M rows (sizes S, M and L).

| Metric | CSV | Parquet | Parquet advantage |
|---|---:|---:|---|
| Size, 100M rows | 5,976 MB | 1,578 MB | **73.6% smaller** (same at every size) |
| Generation speed | ~43 MB/s | ~60 MB/s | faster to write |
| Upload + download, 100M rows, Azure | 13,195 s | 1,943 s | **6.8× faster** |
| Analytics query, MinIO | 2.8–12.4 s | 0.14–1.2 s | **10–20× faster** |

- **Storage and transfer:** Parquet's dictionary encoding and Snappy compression shrink the data by about 4×. That cuts transfer time on every backend, and the gap grows on the cloud backends, where the network is the bottleneck.
- **Queries:** the speedup comes from column pruning and smaller files, not from skipping rows. Changing the query's selectivity (Eurozone at 11.7% of rows vs Switzerland at 1.7%) barely changed query time, because the data is not partitioned.
- **Recommendation:** use Parquet for analytics on object storage, keep files around 100 MB–1 GB, and partition by region or date so selective queries can skip whole files.

![Query speedup heatmap](results/query_speedup_heatmap_Eurozone.png)
![Transfer throughput across backends](results/transfer_throughput_all.png)

The full analysis is in [analysis.ipynb](analysis.ipynb). The written report is [docs/report.pdf](docs/report.pdf), and an interactive dashboard is in [docs/dashboard.html](docs/dashboard.html) (open it in a browser).

---

## How it works

`src/bench.py` runs the whole pipeline for each format and appends one row per run to `results/results.csv`:

1. **Generate:** create the dataset locally in 5M-row chunks (`src/dataset_gen.py`).
2. **Upload:** send the files to the bucket or container (`src/upload.py`).
3. **Download:** pull the files back to `data/tmp/` (`src/download.py`).
4. **List:** time how long it takes to list the objects.
5. **Query:** run an aggregation directly on remote storage with `pyarrow.dataset`, without downloading first.

The benchmark query keeps one region and a 10-day window, then computes `count(value)` and `mean(value)` grouped by `event_type`:

```python
filt = (ds.field("region") == region) & (ds.field("ts") >= start) & (ds.field("ts") < end)
table = dataset.to_table(columns=["event_type", "value"], filter=filt)
table.group_by("event_type").aggregate([("value", "count"), ("value", "mean")])
```

### Dataset

| Column | Type | Description |
|---|---|---|
| `ts` | timestamp | Transaction time, April 2026 |
| `user_id` | int | 1 to 1,000,000 |
| `region` | string | Eurozone, US, UK, Canada, Switzerland |
| `event_type` | string | payment, withdrawal, transfer, deposit |
| `value` | float | Amount drawn from a log-normal distribution that depends on the event type |
| `currency` | string | Local currency of the region; 10% of rows use a foreign currency |
| `status` | string | completed, pending, failed |

| Size | Rows | Files per format |
|---|---:|---:|
| S | 5,000,000 | 1 |
| M | 25,000,000 | 5 |
| L | 100,000,000 | 20 |

Generation is deterministic: the default seed is 42, and each chunk gets its own seed derived from it.

---

## Project structure

```text
├── src/
│   ├── bench.py            # full benchmark pipeline → results/results.csv
│   ├── dataset_gen.py      # synthetic data generation (CSV or Parquet)
│   ├── upload.py           # upload to MinIO / S3 / Azure
│   ├── download.py         # download from MinIO / S3 / Azure
│   ├── test_connection.py  # sanity check for a storage backend
│   └── config.py           # reads .env and builds storage clients
├── analysis.ipynb          # plots, cost estimate and conclusions
├── results/                # benchmark results (results.csv) and figures
├── docs/                   # report (PDF) and interactive dashboard
├── docker-compose.yml      # local MinIO
├── requirements.txt
└── .env.example            # template for credentials
```

Generated data is written to `data/`, which git ignores.

---

## Run it locally (MinIO)

You need Python 3.10+ and Docker. No cloud account is required.

```bash
pip install -r requirements.txt
cp .env.example .env
docker compose up -d
```

1. Open the MinIO console at http://localhost:9001 and log in with `minioadmin` / `minioadmin`.
2. Create a bucket named `ccbd`.
3. Run:

```bash
python src/test_connection.py --storage minio   # upload, read and delete a test object
python src/bench.py --storage minio --size S    # full pipeline, CSV and Parquet
```

Run the commands from the project root. Size `L` needs about 15 GB of free disk space.

### Useful options

```bash
python src/bench.py --storage minio --size M --operation list query    # run only some steps
python src/bench.py --storage minio --size S --region Switzerland      # change the query filter
python src/dataset_gen.py --label S --file-type parquet --seed 42 --clean
python src/upload.py   --storage minio --size S --file-type csv
python src/download.py --storage minio --size S --file-type csv
```

## Run it on the cloud

The same commands work with `--storage aws` or `--storage azure` once `.env` holds the right values.

- **AWS S3:** create a private bucket and an IAM user with `s3:ListBucket` on the bucket, plus `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on `bucket/*`. Then set `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_BUCKET` and `AWS_REGION`.
- **Azure Blob:** create a storage account and a private container. Copy the connection string from *Security + networking → Access keys*, then set `AZURE_CONNECTION_STRING` and `AZURE_CONTAINER`.

To clean up, run `docker compose down -v`. That stops MinIO and deletes its stored data.

---

## Limitations

- Large cloud runs took up to 40+ minutes each, so most configurations were run only once. There are no confidence intervals, and the AWS numbers are noisy.
- The synthetic data is uniformly distributed. Real data, with regional skew and spikes over time, would compress and filter differently.
- Only one query pattern was tested. A query that reads every column would shrink Parquet's advantage.
- The data was not partitioned. Partitioning by region or date is the natural next step and should increase the query speedup.
- MinIO runs on local disk, so its numbers do not reflect real network conditions.
