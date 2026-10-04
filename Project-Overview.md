# Project Overview

## ปัญหา
นักลงทุนรายย่อยที่ลงทุนหุ้นสหรัฐฯ ต้องติดตามข่าวจำนวนมากจากหลายแหล่ง และต้องตีความเองว่าข่าวเป็นบวกหรือลบ

1. ข่าวมาจากหลายแหล่ง ต้องเปิดหลายที่เพื่อติดตามหุ้นตัวเดียว
2. มองภาพรวมไม่ออกว่าข่าวล่าสุดเป็นบวก กลาง หรือลบ
3. ต้องอ่านและตีความเอง ใช้เวลาและต้องมีประสบการณ์
4. ไม่มีเครื่องมือที่ตอบคำถามจากข่าวจริงพร้อมแหล่งอ้างอิง

## วัตถุประสงค์ 5 ข้อ
ค่าเป้าหมายเป็นค่าเบื้องต้น จะยืนยันหลัง PoC เทอม 1

| # | วัตถุประสงค์ | เป้าหมาย |
|---|---|---|
| O1 | Data Lakehouse บน S3 + Iceberg (Raw / Cleaned / Aggregated) | Athena query ≤ 5 วินาที, ข่าวซ้ำ 0%, time travel + schema evolution + reprocess ได้จริง |
| O2 | Pipeline ข่าวใกล้เคียงเวลาจริง (Kafka + Spark Structured Streaming) | ข่าวขึ้นเว็บ ≤ 15 นาที, ทำงาน 7 วันไม่สูญหายข่าว |
| O3 | Sentiment รายข่าวด้วย FinBERT | Macro-F1 ≥ 0.70 บน 300 ข่าวที่ทีมติดป้ายเอง |
| O4 | เว็บแอป Search / Home / Stock Detail | SUS ≥ 68 จากผู้ใช้ 10 คน |
| O5 | LLM สรุปข่าว + News RAG | ไม่แต่งข้อมูล / ตอบถูกพร้อมอ้างอิง ≥ 90% |

## ขอบเขต
| ด้าน | ทำ | ไม่ทำ |
|---|---|---|
| หุ้น | หุ้นสหรัฐฯ ~50 ตัว (Tech, Auto, Energy, Space) | หุ้นไทย, คริปโต |
| ข่าว | ข่าวภาษาอังกฤษ ตั้งแต่ 2020 + ข่าวใหม่ทุก 5–15 นาที | โพสต์โซเชียล (X, Reddit, StockTwits) |
| ราคา | ราคาปิดรายวัน Yahoo Finance ตั้งแต่ 2020 | ราคาระหว่างวัน |
| วิเคราะห์ | sentiment รายข่าว + รายหุ้นรายวัน เทียบราคาปิด | ทำนายราคา, แนะนำซื้อขาย |
| เว็บ | Search, Home (Watchlist), Stock Detail, Ask AI | แอปมือถือ |
| AI | LLM สรุปข่าว, RAG เฉพาะหุ้นในระบบ | ฝึกโมเดลภาษาใหม่ |

> ⚠️ sentiment และคำตอบ AI เป็นข้อมูลประกอบ **ไม่ใช่คำแนะนำการลงทุน**

อ่านเต็ม: [Project Proposal](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/assets/Project_Proposal_Stock_News_Sentiment.pdf) · [01-project-charter](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/01-project-charter.md) · [04-requirements](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/04-requirements.md)
