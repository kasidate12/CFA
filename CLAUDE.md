# CFA Mock App — CLAUDE.md

> Reference สำหรับ Claude และ Developer ในการดูแล / พัฒนา / แก้ไข CFA Mock App
> Last updated: 2026-05-05

---

## Fresh Start — อ่านไฟล์เหล่านี้ก่อนทำงาน

| ไฟล์ | ทำไม |
|------|------|
| `CLAUDE.md` (ไฟล์นี้) | auto-loaded — project overview ทั้งหมด |
| `changelog.md` | ดูว่า version ล่าสุดทำอะไรบ้าง |
| `renew.md` | methodology ที่รอทำ (full re-verify 1,080 ข้อ) |

---

## Project Overview

CFA Mock App เป็น **single-file HTML app** สำหรับฝึกทำ CFA Level I Mock Exam
ทุกอย่างอยู่ในไฟล์เดียว (HTML + CSS + JS + JSON data) ไม่มี dependency นอกจาก Supabase SDK ที่โหลดจาก CDN

- **Current version**: `V9/CFA_Mock_App_v9.html`
- **Data source**: `json/v5_final/*.json` (12 files, 1,080 questions, Mock 1–6) — merged & patched
- **Hosted**: Netlify — `classy-kangaroo-58b69d.netlify.app`
- **Backend**: Supabase — `ujsackkdilztvkwhfghe.supabase.co`

---

## File Structure

```
D:\CFA\
│
├── CLAUDE.md                     ← ไฟล์นี้
├── changelog.md                  ← ประวัติการเปลี่ยนแปลงทุก version
├── renew.md                      ← Methodology: full re-verify 1,080 ข้อ (pending)
│
├── V8/
│   ├── CFA_Mock_App_v8.6.html    ← CURRENT — ใช้งาน / deploy
│   └── CFA_Mock_App_v8.5.html    ← previous
│
├── V7/
│   └── CFA_Mock_App_v7.html      ← clean V7 source (อย่าแตะ)
│
├── python/                       ← Scripts ทั้งหมด
│   ├── extract_answer_pdf.py     ← Extract จาก Answer PDF → json/v5_answer/
│   ├── batch_answer_pdf.py       ← รัน extract 12 sessions
│   ├── merge_sources.py          ← Merge v5 + v5_answer + v5_gemini → v5_final
│   ├── patch_missing.py          ← Override correct_answer ด้วย manual verify
│   ├── build_v9.py               ← Build V9 จาก json/v5_final/
│   ├── reextract_claude.py       ← Re-extract ข้อ missing ด้วย Claude vision
│   ├── monitor_batch.py          ← ดู progress batch extraction
│   ├── extract_gemini.py         ← Gemini extractor จาก Question PDF
│   ├── batch_gemini.py           ← รัน extract_gemini ทั้ง 12 sessions
│   ├── build_v8_6.py             ← Build V8.6 (legacy)
│   ├── reverify_q_pdf.py         ← Re-verify ด้วย Question PDF + Claude vision
│   ├── reextract_q.py            ← Re-extract รายข้อด้วย Claude
│   ├── extract_v5_translate.py   ← Extract PDF → JSON (ครั้งแรก)
│   └── check_all.py              ← QA: ข้อครบ / TH ครบ
│
├── json/                         ← JSON data ทุก version
│   ├── v5/                       ← original extraction
│   ├── v5_answer/                ← จาก Answer PDF (Gemini vision)
│   ├── v5_gemini/                ← จาก Question PDF (Gemini AI)
│   └── v5_final/                 ← MERGED (source of truth สำหรับ build)
│
├── Level 1/
│   └── 02_Mocks/                 ← PDF source files
│       ├── 01_Mock Exam 1 Session 1/
│       │   ├── *_Question_1-90.pdf  ← sequential (page 0 = Q1) ✅
│       │   └── *_Answer_1-90.pdf    ← NOT sequential ❌ (ต้องสร้าง page map)
│       └── ... (12 folders)
│
├── _logs/                        ← audit_report.txt, batch_gemini.log, etc.
├── _debug/                       ← debug images + one-off scripts
├── docs/                         ← flow diagrams, maintenance docs
└── _archive/                     ← เวอร์ชันเก่า
```

---

## App Architecture (V8.6)

### HTML Structure
```
<head>
  <style>          ← CSS ทั้งหมด (~400 lines)
  <script>         ← JSON data (CFA_DATA) — อย่าแตะ ใหญ่มาก
</head>
<body>
  <div.settings>   ← Toolbar: A- A A+, dark mode, ?, ☁
  <div.app>
    #v-home        ← Home screen (select mock, mode, start)
    #v-exam        ← Quiz screen (questions, answers, map)
    #v-result      ← Result screen (score, topic breakdown)
    #v-log         ← Mistakes log
    #v-stats       ← Statistics / history

  Modals:
    #draft-modal   ← Resume session prompt
    #sb-modal      ← Supabase sync
    #date-modal    ← Exam date picker
    #help-modal    ← Keyboard shortcuts

  <script>         ← JS logic ทั้งหมด (~1,200 lines)
    <Supabase CDN>
```

### JavaScript Sections (ใน `<script>` ที่สอง)
```
Store / LocalStorage    loadStore(), saveStore()
Draft / Resume          saveDraft(), loadDraft(), resumeOrStart(), continueSession()
Supabase Sync           sbInit(), sbProgress(), sbMerge(), sbPull(), sbAutoUpload()
Render Home             renderHome(), renderCountdown()
Exam Logic              startSession(), currentQList(), chooseOpt(), finishSession()
Timer                   startTimer(), stopTimer(), renderTimer()
Mistakes Log            renderLog(), toggleExp(), setRating()
Settings                initSettings(), applyTheme(), applyFs()
Reset                   resetAllData()
Init                    sbAutoStart(), renderHome()
```

### State Object
```js
const state = {
  mockId: 1,          // Mock 1-6
  sessionIdx: 0,      // 0 = Session 1, 1 = Session 2
  mode: 'practice',   // 'practice' | 'exam' | 'review'
  lang: 'bi',         // 'en' | 'th' | 'bi'
  qIdx: 0,            // current question index
  answers: {},        // { [questionId]: { choice, correct, flagged, timeMs, topic } }
  qStart: 0,          // timestamp เริ่มต้นข้อปัจจุบัน
  timerId: null,
  timeLeftSec: 0,
};
```

### Store (localStorage `cfa-mock-app-v1`)
```js
{
  attempts: [],       // [{ mockId, sessionIdx, mode, total, correct, date, time, avgMs, flagged }]
  mistakes: [],       // [{ qId, yourChoice, correct, topic, reviewed, rating, date }]
  streak: 0,
  bestStreak: 0,
  lastStudyDate: null,
  examDate: null,
  theme: 'light',
  fs: '1',            // font zoom: '0.9' | '1' | '1.15'
}
```

### Draft Keys (localStorage)
```
cfa-draft-v2-{mockId}_{sessionIdx}_{mode}
เช่น: cfa-draft-v2-1_0_practice
```

---

## Supabase Setup

### Table: `public.progress`
```sql
create table public.progress (
  user_id    uuid primary key references auth.users(id) on delete cascade,
  data       jsonb not null default '{}',
  updated_at timestamptz not null default now()
);
```

### RLS Policies
- Users read/write own data only (`auth.uid() = user_id`)

### Data shape ใน `data` column
```json
{
  "attempts": [...],
  "mistakes": [...],
  "streak": 0,
  "bestStreak": 0,
  "lastStudyDate": null,
  "examDate": null,
  "drafts": {
    "cfa-draft-v2-1_0_practice": { ...draft object... }
  }
}
```

---

## How to Build New Version

### Option A: แก้ใน VSCode โดยตรง
1. เปิด `V8/CFA_Mock_App_v8.6.html`
2. แก้ JS/CSS ใน `<script>` ที่สอง หรือ `<style>`
3. Save → test ใน Live Server
4. Deploy ขึ้น Netlify

### Option B: สร้าง patch script (แนะนำสำหรับ feature ใหญ่)
```python
# สร้าง build_v9.py
SRC = r"D:\CFA\V8\CFA_Mock_App_v8.6.html"
OUT = r"D:\CFA\V9\CFA_Mock_App_v9.html"

# ใช้ patch() function pattern เหมือน build_v8.py
# แต่ละ patch ต้องมี unique old string
# Run validation checks หลัง patch ทุกครั้ง
```

### Deploy to Netlify
1. ไปที่ `app.netlify.com` → `classy-kangaroo-58b69d`
2. คลิก **Deploys** → ลากไฟล์ HTML ใหม่ไปวาง
3. URL เดิม auto-update ทันที

---

## Common Tasks

### เพิ่ม Mock ใหม่ (Mock 7+)
```bash
# 1. วาง PDF ใน Level 1\02_Mocks\<folder>\
# 2. เพิ่ม session key ใน SESSION_MAP ของทุก script
# 3. Extract
py D:\CFA\python\extract_v5_translate.py
# 4. QA
py D:\CFA\python\check_all.py
# 5. Build
py D:\CFA\python\build_v7.py
# 6. Apply V8+ patches
py D:\CFA\python\build_v8.py
```

### Fix ข้อที่ผิด/ตารางหาย
```bash
py D:\CFA\python\reextract_q.py mock3_session1 42
py D:\CFA\python\reextract_q.py mock4_session1 31 36 38 40
```

### Reset User Data
- ใน app: กด ☁ → Reset all progress (Danger Zone)
- ใน Supabase SQL: `delete from public.progress;`
- localStorage: เปิด Console → `localStorage.clear(); location.reload();`

---

## Session Key Reference

| Key | Mock | Session |
|---|---|---|
| `mock1_session1` | Mock 1 | Session 1 |
| `mock1_session2` | Mock 1 | Session 2 |
| `mock2_session1` | Mock 2 | Session 1 |
| `mock2_session2` | Mock 2 | Session 2 |
| `mock3_session1` | Mock 3 | Session 1 |
| `mock3_session2` | Mock 3 | Session 2 |
| `mock4_session1` | Mock 4 | Session 1 |
| `mock4_session2` | Mock 4 | Session 2 |
| `mock5_session1` | Mock 5 | Session 1 |
| `mock5_session2` | Mock 5 | Session 2 |
| `mock6_session1` | Mock 6 | Session 1 |
| `mock6_session2` | Mock 6 | Session 2 |

---

## Release Checklist

- [ ] ทดสอบ Practice mode + Exam mode ครบ
- [ ] ตอบข้อแล้ว toast "☁ Auto-saved" ขึ้น
- [ ] Resume modal ขึ้นเมื่อมี draft ค้างอยู่
- [ ] Reset data ทำงาน (ล้างทั้ง localStorage + Supabase)
- [ ] Font size A− / A / A+ ทำงาน
- [ ] Dark mode ทำงาน
- [ ] Deploy Netlify → test บน iPad
