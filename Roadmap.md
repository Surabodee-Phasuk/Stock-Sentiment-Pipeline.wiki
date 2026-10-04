# Roadmap

## เทอม 1/2569 — Proof of Concept
พิสูจน์ว่าเครื่องมือแต่ละตัวใช้งานได้จริง

| งาน | เกณฑ์ผ่าน | Issue |
|---|---|---|
| ดึงข่าวสดและราคา | ดึงข่าวและราคาของ 10 หุ้นได้ครบ | F1-01, F1-02 |
| Kafka → Spark → Iceberg | ข่าวใหม่ปรากฏในตารางภายใน 15 นาที | F2-02 |
| ราคาปิดแบบ batch | Query ข่าวคู่กับราคาผ่าน Athena ได้ | F2-04 |
| Time travel และ reprocess | สาธิตได้กับข่าวชุดทดสอบ | F2-05, F3-04 |
| FinBERT | วัด F1 บน 100 ข่าว และข่าวต่อวินาที | F3-01, F3-02 |
| LLM สรุปข่าว | สรุป 5 ชิ้น ตรวจด้วยคน พร้อมค่าใช้จ่ายต่อชิ้น | F6-01 |
| News RAG | ตอบ 10 คำถามทดสอบได้ | F7-01 |
| UX/UI | Prototype ครบ 4 หน้า, Stock Detail ดึงข้อมูลจริงได้ | F5-01, F5-02 |

## เทอม 2/2570 — พัฒนาเต็ม
ขยายเป็น ~50 หุ้น และผ่านเป้าหมาย O1–O5 (ดู [[Project Overview]])

## Milestones
| | เนื้อหา |
|---|---|
| M0 | Planning ready — ขอบเขต สถาปัตยกรรม โครงสร้าง repo และ branch ตกลงแล้ว |
| M1 | Infra ready — AWS, Kafka + Spark local, CI |
| M2 | PoC ingestion |
| M3 | PoC lakehouse |
| M4 | PoC models (FinBERT, LLM, RAG) |
| M5 | PoC UI |
| M6 | Full build (เทอม 2) |
| M7 | Evaluation — ผ่าน O1–O5 (เทอม 2) |

สถานะล่าสุดของทุกงาน: [BOARD](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/issues/BOARD.md) · รายละเอียด: [10-roadmap-and-milestones](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/10-roadmap-and-milestones.md)
