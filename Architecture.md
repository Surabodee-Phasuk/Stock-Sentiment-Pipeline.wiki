# Architecture

ข้อมูลเข้า **2 ทาง** แต่ลงตาราง Iceberg **ชุดเดียวกัน** — นี่คือสิ่งที่โครงงานต้องพิสูจน์ว่า Data Lakehouse ทำงานได้จริง

```mermaid
flowchart LR
    Y[Yahoo Finance<br/>ราคาปิดวันละครั้ง] --> SB[Spark batch<br/>ราคา + reprocess]
    N[RSS / News API<br/>ทุก 5-15 นาที] --> K[Kafka] --> SS[Spark Structured Streaming<br/>+ FinBERT]
    subgraph LH[S3 + Apache Iceberg]
      R[Raw] --> C[Cleaned] --> A[Aggregated]
    end
    SB --> LH
    SS --> R
    LH --> G[Glue + Athena]
    G --> W[Web App]
    C --> AI[LLM + News RAG]
```

| เส้นทาง | ทำอะไร |
|---|---|
| **Streaming** | ข่าวใหม่ → Kafka topic `stock-news` → Spark Structured Streaming → ตัดซ้ำ + FinBERT → Iceberg |
| **Batch** | ราคาปิดรายวันจาก Yahoo Finance วันละครั้ง และงาน reprocess sentiment จากชั้น Raw เมื่อเปลี่ยนโมเดล |
| **Serving** | เว็บแอปอ่านชั้น Aggregated ผ่าน Athena; LLM และ RAG ใช้ข่าวจากชั้น Cleaned |

## Tech stack
| Layer | Tool |
|---|---|
| Ingestion | Kafka |
| Processing | Spark Structured Streaming, Spark batch |
| Sentiment | FinBERT (pretrained) |
| Storage | Amazon S3 + Apache Iceberg |
| Catalog / Query | AWS Glue + Amazon Athena |
| AI (เทอม 2) | LLM + RAG — ผู้ให้บริการยังไม่ล็อก |
| Web App | ยังไม่ล็อก (ตัดสินใจใน F5-01) |

ทำไมเลือกแบบนี้: ดู [ADR ทั้งหมด](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/adr/)

## โครงสร้าง repository
```
config/      tickers.yaml
infra/       docker-compose (Kafka, Spark), AWS setup
ingestion/   news → Kafka, Yahoo Finance daily close
streaming/   Spark Structured Streaming + FinBERT
batch/       ราคาปิด, aggregation รายวัน, reprocess
lakehouse/   Iceberg DDL, Athena queries, demos
sentiment/   FinBERT wrapper, gold set, eval
ai/          LLM summary + News RAG
webapp/      Web App + API
tests/       integration / e2e / reliability
docs/        design docs, ADR, issues + BOARD
```
แต่ละโฟลเดอร์มี README บอกขอบเขตและเจ้าของ — ห้ามสร้างโฟลเดอร์ระดับบนใหม่โดยไม่มี ADR

อ่านเต็ม: [06-system-architecture](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/06-system-architecture.md)
