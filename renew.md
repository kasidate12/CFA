# Full Re-Verification Plan — ตรวจทุกข้อจาก Answer PDF

## ปัญหาที่ต้องการแก้

Q61 mock3_session2 เป็นตัวอย่าง: explanation ผิดตั้งแต่ extract ครั้งแรก
(บอก C ถูกทั้ง correct_answer และ explanation แต่จริงๆ ต้องเป็น A)
— audit เดิมตรวจไม่เจอเพราะเช็คแค่ว่า correct_answer ตรงกับ explanation หรือเปล่า

## ขั้นตอน

### Step 1 — สร้าง Page Map สำหรับ Answer PDF ทุกไฟล์

Answer PDF ไม่ได้เรียงตามหมายเลขข้อ ต้องสแกนก่อน

```python
# สำหรับแต่ละ session:
# วน loop ทุกหน้า (90 หน้า) → ถาม Claude "Q หมายเลขอะไรอยู่ในหน้านี้"
# เก็บเป็น dict {qnum: page_index}
# บันทึกเป็น JSON: D:\CFA\page_maps\mock3_session2_map.json
```

ค่าใช้จ่าย: 90 calls × 12 PDFs = **1,080 calls** (~$1–2)

### Step 2 — ตรวจทุกข้อจาก Answer PDF

```python
# สำหรับแต่ละข้อ (1,080 ข้อ):
# 1. เปิด Answer PDF หน้าที่ถูกต้อง (จาก page map)
# 2. ถาม Claude "correct answer คืออะไร? A/B/C only"
# 3. เปรียบเทียบกับ correct_answer ใน JSON
# 4. ถ้าไม่ตรง → flag และแก้ไข
```

ค่าใช้จ่าย: 1,080 calls (~$2–3)

**รวมทั้งหมด: ~$4–5 / ใช้เวลา ~30–60 นาที**

### Step 3 — แก้ JSON + Rebuild V8

```python
# หลัง verify ครบ:
python D:\CFA\python\build_v8_6.py
python D:\CFA\verify_v86.py
```

## Script ที่ต้องเขียน

| ไฟล์ | หน้าที่ |
|------|---------|
| `D:\CFA\build_page_maps.py` | Scan Answer PDFs → สร้าง page map ทั้ง 12 sessions |
| `D:\CFA\verify_all_answers.py` | ตรวจ 1,080 ข้อ จาก page map + Answer PDF |

## Answer PDF Paths

```
D:\CFA\Level 1\02_Mocks\01_Mock Exam 1 Session 1\Mock Exam 1 Session 1_Answer_1-90.pdf
D:\CFA\Level 1\02_Mocks\02_Mock Exam 1 Session 2\Mock Exam 1 Session 2_Answer_1-90.pdf
... (12 files)
D:\CFA\Level 1\02_Mocks\12_Mock Exam 6 Session 2\Mock Exam 6 Session 2_Answer_1-90.pdf
```

## หมายเหตุ

- Question PDF เรียงตามหมายเลขข้อถูกต้อง (page 0 = Q1) ใช้สำหรับ reextract
- Answer PDF ไม่เรียงตาม QID — ต้องใช้ page map เท่านั้น
- บาง session อาจมี offset คงที่ ให้ตรวจ 5 หน้าแรกก่อนเพื่อ detect pattern
