# Stock News Sentiment

ระบบติดตามและสรุปทิศทางความรู้สึกของข่าวหุ้นแบบใกล้เคียงเวลาจริง เพื่อสนับสนุนการติดตามข้อมูลของนักลงทุนรายย่อย

> Senior Capstone Project, Computer Science, Thammasat University
> สถานะ: **เทอม 1/2569 — Proof of Concept**

ระบบติดตามทิศทางข่าวหุ้นสหรัฐฯ ~50 ตัวบน **Data Lakehouse (Amazon S3 + Apache Iceberg)** จำแนก sentiment รายข่าวด้วย **FinBERT** แสดงภาพรวมเทียบกับราคาปิดรายวันบนเว็บแอป และในเทอม 2 จะเพิ่ม **LLM สรุปข่าว** กับ **News RAG** ที่ตอบคำถามพร้อมแหล่งอ้างอิง

## เริ่มอ่านจากตรงไหน
| ถ้าคุณอยาก… | อ่านหน้า |
|---|---|
| เข้าใจว่าโปรเจกต์ทำอะไร และทำไม | [[Project Overview]] |
| ดูว่าระบบต่อกันยังไง | [[Architecture]] |
| รู้ว่าข้อมูลเก็บที่ไหน หน้าตาอย่างไร | [[Data Lakehouse]] |
| เริ่มทำงาน: หยิบ issue, ตั้งชื่อ branch, เปิด PR | [[Development Workflow]] |
| ดูว่าแต่ละเทอมต้องส่งอะไร | [[Roadmap]] |
| รู้ว่าใครดูแลส่วนไหน | [[Team]] |
| ความหมายของคำในโปรเจกต์ | [[Glossary]] |

- **[`docs/`](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/README.md)** ใน repo = spec ฉบับจริง (requirements, data contract, ADR, issues) ถูก review ผ่าน PR
