# Data Lakehouse

## สามชั้น
| ชั้น | เก็บอะไร | ใช้ทำอะไร |
|---|---|---|
| **Raw** | ข่าวดิบ, ราคาปิดดิบ | ต้นฉบับสำหรับ reprocess เมื่อเปลี่ยนโมเดล |
| **Cleaned** | ข่าวที่ตัดซ้ำแล้ว + sentiment จาก FinBERT, ราคาปิด | แหล่งข้อมูลของ LLM และ RAG |
| **Aggregated** | สรุป sentiment รายหุ้นรายวัน + ราคาปิด | เว็บแอปอ่านผ่าน Athena |

## ตาราง (Glue database `stock_sentiment`)
| ชั้น | Table |
|---|---|
| Raw | `raw_news`, `raw_daily_price` |
| Cleaned | `clean_news`, `news_sentiment`, `daily_price` |
| Aggregated | `sentiment_daily` |

## สิ่งที่ต้องสาธิตได้
- **ตัดข่าวซ้ำ** — `news_id` = hash ของ URL, MERGE ลงชั้น Cleaned → duplicate rate = 0%
- **Time travel** — query ตาราง ณ snapshot ก่อนหน้า
- **Schema evolution** — เพิ่มคอลัมน์โดยไม่เขียนข้อมูลเก่าใหม่
- **Reprocess** — รัน FinBERT ใหม่จากชั้น Raw ด้วย `model_version` ใหม่ โดยไม่ดึงข่าวใหม่
- **Batch + streaming ตารางเดียว** — query ข่าวคู่ราคาผ่าน Athena ≤ 5 วินาที

## ข้อตกลงข้อมูล
- ticker ตัวพิมพ์ใหญ่ ต้องอยู่ใน `config/tickers.yaml`
- เวลาเป็น ISO 8601 / UTC; วันซื้อขายใช้ `trade_date`
- sentiment: `positive` / `neutral` / `negative`
- เก็บ URL ต้นทางเสมอ (ใช้อ้างอิงใน RAG)

อ่านเต็ม (schema ทุกฟิลด์): [05-data-design](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/05-data-design.md)
