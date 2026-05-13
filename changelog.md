# CFA Mock App — Changelog

> ประวัติการพัฒนาทั้งหมด ตั้งแต่ V7 จนถึง V8.5
> Last updated: 2026-05-04

---

## V8.5 — Reliable Draft Upload (2026-05-04)

**ปัญหา:** Draft ไม่ sync ข้ามเครื่อง เพราะ `sbAutoUpload()` ไม่ได้ถูกเรียกเมื่อ user ไม่ได้ sign in ตอนทำข้อ

**แก้:**
- `saveDraft()` — upload ขึ้น Supabase ทันทีทุกครั้งที่ตอบข้อ (ถ้า signed in) แทนที่จะรอทุก 5 ข้อ
- `sbAutoStart()` — หลัง reconnect และ pull สำเร็จ จะ push local data ขึ้น cloud ด้วยทันที

**Patches:** 2

---

## V8.4 — Cross-Device Draft Sync (2026-05-04)

**ปัญหา:** Draft บันทึกแค่ใน localStorage ของเครื่องนั้น ไม่ได้อยู่ใน Supabase

**แก้:**
- `sbProgress()` — รวม drafts ทุก key ที่ขึ้นต้นด้วย `DRAFT_PFX` จาก localStorage ใส่ใน payload ด้วย
- `sbMerge()` — merge drafts จาก local และ remote โดยใช้ `savedAt` ล่าสุดชนะ
- `sbPull()` — หลัง merge สำเร็จ restore drafts กลับลง localStorage ของเครื่องใหม่
- `saveDraft()` — upload ทุก 5 ข้อ (ปรับใน V8.5 เป็นทุกข้อ)

**Patches:** 4

---

## V8.3 — UI Fixes (2026-05-04)

**ปัญหา:**
1. Keyboard shortcut bar (`A B C answer ← → nav F flag M map Esc exit`) แสดงบนหน้าจอใหญ่
2. ปุ่ม A− A A+ ไม่ทำงาน เพราะ child elements ใช้ hardcoded `px` ไม่ scale ตาม `--fs` variable

**แก้:**
- `.kbd-hint` — เพิ่ม `display:none !important` override media query ทุกขนาดหน้าจอ
- `applyFs()` — เปลี่ยนจาก CSS variable `--fs` มาใช้ `zoom` property บน `.app` container โดยตรง

**Patches:** 2

---

## V8.2 — Resume Session (2026-05-04)

**Feature:** ทำ mock ค้างไว้ กลับมาเลือกได้ว่าจะทำต่อหรือเริ่มใหม่

**Implementation:**
- `DRAFT_PFX = 'cfa-draft-v2-'` — draft key per mock+session+mode
- `saveDraft()` — save state ลง localStorage หลังทุกคำตอบ (qIdx, answers, timeLeftSec)
- `loadDraft()` / `clearDraft()` — read/delete draft
- `resumeOrStart()` — แทน `startSession()` บน start-btn, ตรวจ draft ก่อน
- `continueSession()` — restore state จาก draft แล้วเข้า exam view
- `freshStart()` — ล้าง draft แล้ว start ใหม่
- Draft modal — popup แสดง "ทำค้างไว้ X ข้อ · บันทึกเมื่อ HH:MM"
- `finishSession()` — clearDraft() อัตโนมัติเมื่อจบ session

**Patches:** 6

---

## V8.1 — Per-Attempt Timestamp (2026-05-04)

**ปัญหา:** Merge logic ใช้ `mockId + sessionIdx + date` เป็น unique key — ทำ mock เดิมซ้ำวันเดียวกันเก็บแค่ครั้งแรก

**แก้:**
- เพิ่ม `timeStr()` function — returns `"HH:MM"`
- เพิ่ม `time: timeStr()` field ใน attempt record
- Merge dedup key เปลี่ยนเป็น `mockId + sessionIdx + date + time`

**Patches:** 3

---

## V8.0 — Major Feature Release (2026-04-24)

**Base:** ปรับจาก `V7/CFA_Mock_App_v7.html` (clean source)

### Feature 1: Enhanced Mistakes Tab
- Group mistakes by topic พร้อม weakness bar แสดง % ข้อผิดต่อ topic
- Subtopic badge แสดงหมวดย่อยแต่ละข้อ
- ปุ่ม "เหตุผล" — toggle expand explanation TH สำหรับ correct และ wrong choice
- Star rating 1–5 (Easy → Brutal) บันทึกลง localStorage
- `renderLog()` ถูก rewrite ใหม่ทั้งหมด

### Feature 2: Supabase Cloud Sync
- Supabase JS SDK โหลดจาก CDN (`@supabase/supabase-js@2`)
- Modal ☁ — กรอก Project URL + Anon Key + Email/Password ครั้งเดียว
- `sbSignIn()` / `sbSignUp()` / `sbSignOut()`
- `sbAutoStart()` — auto-reconnect เมื่อเปิด app ถ้ามี session เก่า
- `sbAutoUpload()` — upload อัตโนมัติหลังจบ session, ตอน switch tab, ตอนปิด browser
- `sbPull()` / `sbPush()` — manual sync
- `sbMerge()` — merge attempts/mistakes โดยไม่ทับข้อมูลเดิม
- ☁ sync button ใน toolbar (เปลี่ยนสีเขียวเมื่อ connected)

### Feature 3: Reset All Data
- Danger Zone ใน Supabase modal
- ล้างทั้ง localStorage + Supabase พร้อมกัน
- Confirm dialog ก่อนลบ

**Patches:** 6 (base) + 1 (reset) = 7 patches จาก V7

---

## V7.0 — Stable Release (2026-04-20)

**Base:** สร้างจาก JSON data 12 sessions (Mock 1–6)

**Features:**
- Practice / Exam / Review mode
- EN / TH / Bilingual toggle
- Mistakes log + Mark reviewed + Retry
- Stats page + attempt history
- Exam timer (90 วินาที/ข้อ)
- Question map
- Flag questions
- Keyboard shortcuts (A/B/C, ←/→, F, M, Esc)
- Dark mode
- Font size (A− A A+)
- Streak tracking
- Exam countdown

**Data:** 1,080 questions, explanation_th ครบทุกข้อ, exhibit tables 127 tables

**Scripts:**
- `build_v7.py` — rebuild HTML จาก JSON
- `check_all.py` — QA validation
- `reextract_q.py` — fix รายข้อจาก PDF
- `reextract_v7.py` — batch re-extract

---

## Supabase Setup Log (2026-05-04)

| Step | Action | Result |
|---|---|---|
| 1 | สร้าง account Supabase | ✅ |
| 2 | สร้าง project `CFA_Mock_Art` (ap-northeast-1 Tokyo) | ✅ |
| 3 | รัน SQL สร้าง `progress` table + RLS policies | ✅ |
| 4 | ปิด "Confirm email" ใน Auth → Sign In/Providers | ✅ (off by default) |
| 5 | Sign up ผ่าน app ด้วย `a.kasidate@gmail.com` | ✅ |
| 6 | Deploy V8.5 บน Netlify `classy-kangaroo-58b69d` | ✅ |
| 7 | Sign in บน iPad → cross-device sync ทำงาน | ✅ |

---

## Netlify Deploy Log

| Version | Date | Notes |
|---|---|---|
| V8.0 | 2026-04-24 | Initial deploy |
| V8.1 | 2026-05-04 | timestamp fix |
| V8.2 | 2026-05-04 | resume feature |
| V8.3 | 2026-05-04 | UI fixes |
| V8.4 | 2026-05-04 | draft sync |
| V8.5 | 2026-05-04 | reliable upload |

**URL:** `https://classy-kangaroo-58b69d.netlify.app`
