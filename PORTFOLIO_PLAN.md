# Portfolio plan

My day job for the last four years has been AWS Glue, EMR and Databricks pipelines at
Infosys. None of that code can leave the client, so this GitHub has looked thinner than
the work behind it. This repo tracks five public projects that rebuild the same patterns
on open data, one at a time, in the order below.

Rules I'm holding myself to: one project open at a time, a real commit every working
day while it's open, and every repo ends with a "what broke" section and a v1.0 tag.

## The ladder

| # | Repo | Tier | Target window |
|---|------|------|---------------|
| 1 | `api-to-s3-elt` | Foundation | 26 – 28 Dec 2026 |
| 2 | `retail-medallion-lakehouse` | Medium | 29 Dec 2026 – 3 Jan 2027 |
| 3 | `streaming-orders-pipeline` | Medium | 4 – 9 Jan 2027 |
| 4 | `dbt-rag-analytics-agent` | Complex | 11 – 20 Jan 2027 |
| 5 | `end-to-end-observability-stack` | Complex (capstone) | 22 – 31 Jan 2027 |

Dates slip forward if a day is missed. I'd rather compress a plan than fake a commit.

### 1. api-to-s3-elt

- **Data:** NYC 311 service requests (Socrata API, no key needed, offset pagination).
- **Stack:** Python, requests, boto3, S3 (LocalStack or moto locally), Athena DDL with
  partition projection, DuckDB as the local query stand-in, pytest, GitHub Actions.
- **Why it matters:** every pipeline I've run starts with an API that times out halfway
  through page 40. Re-running a day has to overwrite, not duplicate. That's the whole
  project.

### 2. retail-medallion-lakehouse

- **Data:** synthetic POS, e-commerce and CRM CSVs with a realistic schema, plus a
  scripted schema change (new column, renamed column) to show drift handling.
- **Stack:** Databricks Auto Loader, Delta Lake Bronze/Silver/Gold, dbt staging → marts
  with tests, a dbt-expectations quality gate, Airflow DAG, Terraform for S3/IAM.
  Local fallback: Spark local mode + delta-spark.
- **Why it matters:** schema drift was the real pain in my last client pipeline. Auto
  Loader's rescued data column is the thing I want to show working, not just mention.

### 3. streaming-orders-pipeline

- **Data:** a generator producing order events, with deliberate late and duplicate events.
- **Stack:** Redpanda (Kafka API) locally or Kinesis, Spark Structured Streaming,
  Delta sink, Streamlit or Grafana dashboard.
- **Why it matters:** batch habits break on streams. Watermarks, late data and
  idempotent writes need to be reasoned about in writing, so the README carries that.

### 4. dbt-rag-analytics-agent

- **Data:** the Gold marts from project 2.
- **Stack:** dbt semantic layer (MetricFlow), dbt MCP server, Amazon Bedrock for RAG
  over model docs, DuckDB for local runs. A tool-routing agent sends metric questions
  to the semantic layer and only uses retrieval for "why" questions.
- **Why it matters:** LLM-written SQL gets the join wrong often enough to matter. A
  20–30 question eval comparing semantic-layer answers to raw LLM SQL makes that
  measurable instead of anecdotal.

### 5. end-to-end-observability-stack

- **Data:** one of the pipelines above (likely project 2).
- **Stack:** OpenLineage lineage, freshness SLAs, anomaly checks with alerts to
  Slack/email, a written runbook.
- **Why it matters:** the job I actually get paged for isn't building pipelines, it's
  knowing they broke before the business does. The repo includes a simulated incident
  and the fix.

## Existing repos

Audit notes from 26 Dec 2026 are in [AUDIT.md](AUDIT.md). Nothing gets archived or
deleted without a separate decision.

## Progress

- 26 Dec 2026: plan written, audit done, `api-to-s3-elt` day 1 started.
