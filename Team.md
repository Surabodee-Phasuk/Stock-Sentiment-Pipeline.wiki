# Team

| | ชื่อ | รหัส | Primary |
|---|---|---|---|
| **M1** | สุรบดี ผาสุข | 6609650707 | Data Platform / Ingestion / Lakehouse |
| **M2** | รพินทร์ นะราช | 6609650624 | Processing / Sentiment / Web App |

ใช้แบบ **Primary + Secondary Owner**: แต่ละคนดูแลส่วนหลักของตน แต่ต้องเข้าใจ pipeline ทั้งระบบพอที่จะ review, debug และนำเสนอได้

## ใครดูแลโฟลเดอร์ไหน
| โฟลเดอร์ | Owner |
|---|---|
| `infra/`, `config/`, `ingestion/`, `lakehouse/` | M1 |
| `streaming/` | M1 (Raw/Cleaned), M2 (FinBERT) |
| `sentiment/`, `batch/`, `webapp/` | M2 |
| `ai/`, `tests/` | M1 + M2 |

## งานร่วม
สถาปัตยกรรม, review schema, integration test, LLM summary + News RAG, นำเสนอและ demo

ทุก PR ต้องได้รับ review จากสมาชิกอีกคนก่อน merge
