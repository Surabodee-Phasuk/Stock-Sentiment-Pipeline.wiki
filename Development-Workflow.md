# Development Workflow

## กฎหลัก: 1 issue = 1 branch = 1 PR
ทุกงานมี issue อยู่แล้วใน [BOARD](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/issues/BOARD.md) **พร้อมชื่อ branch ที่กำหนดไว้แล้ว — ใช้ชื่อนั้นตรงตัว ห้ามตั้งเอง**

ไม่มี issue = ห้ามเริ่มเขียนโค้ด

## ขั้นตอน
```bash
# 1. หา issue ใน docs/issues/BOARD.md แล้วดู field "Branch:"
# 2. สร้าง branch จาก main ล่าสุด
git checkout main && git pull origin main
git checkout -b feat/f1-01-news-collector

# 3. ทำงาน + commit แบบ Conventional Commits
git commit -m "feat(ingestion): add RSS collector for 10 tickers"

# 4. ก่อนเปิด PR: sync main + รัน checks
git fetch origin main && git merge origin/main
ruff check . && ruff format --check . && pytest

# 5. push แล้วเปิด PR เข้า main
git push -u origin feat/f1-01-news-collector
```

## ชื่อ branch
```
<type>/<issue-id>-<slug>
```
| type | ใช้เมื่อ | ตัวอย่าง |
|---|---|---|
| `feat` | ฟีเจอร์ใหม่ | `feat/f1-01-news-collector` |
| `fix` | แก้บั๊ก | `fix/f2-08-dedup-null-url` |
| `docs` | เอกสาร | `docs/f3-05-add-issue` |
| `chore` | config / infra / CI | `chore/infra-02-aws-foundation` |
| `test` | ทดสอบ / วัดผล | `test/f3-03-goldset-300-eval` |
| `exp` | PoC ที่ผลคือรายงาน | `exp/f2-05-time-travel-schema-evolution` |

## Branches หลัก
- `main` — protected: ห้าม push ตรง, merge ผ่าน PR (squash) เท่านั้น, ต้องผ่าน CI และ review จากสมาชิกอีกคน
- ไม่มี `develop` (ทีม 2 คน ใช้ trunk-based)
- Tags: `v0.1-poc` จบเทอม 1, `v1.0` จบเทอม 2

## Pull Request
- Title: `[F1-01] Short summary`
- Body ตาม PR template: ลิงก์ issue, สิ่งที่เปลี่ยน, หลักฐาน, checklist
- **ใน PR เดียวกัน** ต้องอัปเดต: ไฟล์ issue (checklist, Status, PR, Evidence) + แถวใน BOARD.md
- เปลี่ยน schema → แก้ `docs/05-data-design.md`; เปลี่ยนการตัดสินใจ → เพิ่ม ADR

## มีงานใหม่ที่ไม่อยู่ใน board?
1. เปิด branch `docs/<feature>-<NN>-add-issue` เพิ่มไฟล์ issue (เลขถัดไป) + แถวใน BOARD → PR
2. merge แล้วค่อยสร้าง branch ของงานตามชื่อใน issue ใหม่

## สำหรับ AI agent (Claude ฯลฯ)
ใช้ branch ตาม issue เท่านั้น ถ้าเครื่องมือบังคับชื่ออื่นให้หยุดถามคน ห้ามเปิด PR ถ้าไม่ได้ถูกขอ และห้าม merge เอง

กฎเต็ม: [docs/agents.md](https://github.com/Surabodee-Phasuk/Stock-Sentiment-Pipeline/blob/main/docs/agents.md)
