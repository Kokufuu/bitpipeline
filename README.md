# BitPipeline

This project is designed as a portfolio for Data Engineering best practices,
showcasing **batch, streaming, and analytics pipelines** using Bitcoin blockchain data.

## 🚀 Project Phases

### Phase 1 – Batch Processing
**Goal**: Showcase designing both relational data warehouses and modern lakehouse architectures.
- **ETL pipeline**: Extract → Transform (normalized schema) → Load into SQLite.
- **ELT pipeline**: Extract → Load raw JSON into Bronze table → Transform into Silver/Gold tables.

### Phase 2 – Streaming Pipelines
**Goal**: Showcase designing real-time streaming pipelines with message brokers.
- Kafka producers stream live mempool data.
- Kafka consumers process events into hot stores and Lakehouse Bronze layer.

### Phase 3 – Dashboards
**Goal**: Showcase visualizing data using Streamlit and Grafana.
- **Realtime dashboard**: live blockchain metrics from streaming data.
- **Historical dashboard**: analytics & trends from Gold layer.

## 🔧 Tech Stack
- **Python** (ETL/ELT, producers, consumers)
- **SQLite, Delta Lake/Parquet** (storage layers)
- **Kafka** (streaming)
- **Streamlit / Grafana** (dashboards)

---
