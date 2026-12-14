# 📦 รายการไฟล์ทั้งหมดในโปรเจกต์ (`v13.9.5`) & ขั้นตอนการอัปเดตบน GitHub

## 1. โครงสร้างไฟล์ทั้งหมดใน Repository ของคุณ (ครบทุกไฟล์ 100%)

```text
3-month-feminine-sculpting-plan/
├── index.html                           # 🌟 ไฟล์แอปหลักเวอร์ชันสมบูรณ์ (v13.9.5)
├── README.md                            # เอกสารแนะนำโปรเจกต์และฟีเจอร์หลัก (v13.9.5)
├── CHANGELOG.md                         # ประวัติการอัปเดตเวอร์ชันทั้งหมด (v13.9.5)
├── GITHUB_UPDATE_GUIDE.md               # คู่มือและเช็กลิสต์การอัปเดตขึ้น GitHub
├── docs/
│   ├── GETTING_STARTED.md               # คู่มือการติดตั้งและเปิดใช้งาน (v13.9.5)
│   ├── ARCHITECTURE.md                  # โครงสร้างทางเทคนิคของระบบ (v13.9.5)
│   └── PILATES_SLIDE_BOARD_GUIDE.md     # คู่มือท่าฝึกบอร์ดสไลด์พิลาทิส 4 ท่า (MTF)
└── images/                              # ✅ ไฟล์ภาพโปสเตอร์แนวตั้งทั้ง 11 ไฟล์
    ├── day1.jpg
    ├── day2.jpg
    ├── day3.jpg
    ├── day4.jpg
    ├── day5.jpg
    ├── day6.jpg
    ├── day7.jpg
    ├── slideboard_guide.jpg
    ├── kettlebell.jpeg
    ├── ab_crunch.jpeg
    └── sliding ab glider machine.jpeg
```

## 2. วิธีอัปเดตขึ้น GitHub (เลือกวิธีที่สะดวกที่สุด)

### วิธีที่ A: อัปเดตผ่านหน้าเว็บไซต์ GitHub โดยตรง
1. **อัปเดตไฟล์ `index.html`:** เปิดไฟล์ `index.html` บน GitHub → กดรูปดินสอ (**Edit this file**) → ลบโค้ดเดิมทั้งหมด (`Ctrl+A` → `Delete`) → วางโค้ด **`index.html` (`v13.9.5`)** ฉบับเต็มลงไป → กด **`Commit changes`**
2. **อัปเดตไฟล์เอกสาร (`README.md`, `CHANGELOG.md`, `GITHUB_UPDATE_GUIDE.md`, `docs/GETTING_STARTED.md`, `docs/ARCHITECTURE.md`):** คัดลอกเนื้อหาแต่ละไฟล์จากแถบด้านขวาไปวางแทนที่ของเดิมแล้วกด **`Commit changes`**
3. **ตรวจสอบโฟลเดอร์ `images/`:** ตรวจสอบว่ามีไฟล์ภาพทั้ง 11 ไฟล์ (`day1.jpg`–`day7.jpg`, `slideboard_guide.jpg`, `kettlebell.jpeg`, `ab_crunch.jpeg`, `sliding ab glider machine.jpeg`) อยู่ในโฟลเดอร์ `images/` บน GitHub ครบถ้วน

### วิธีที่ B: อัปเดตผ่าน Git Command Line (Terminal / VS Code)

```bash
# 1. ตรวจสอบสถานะไฟล์ที่แก้ไข
git status

# 2. เพิ่มไฟล์ทั้งหมดเข้า Staging
git add index.html README.md CHANGELOG.md GITHUB_UPDATE_GUIDE.md docs/ images/

# 3. บันทึกการเปลี่ยนแปลง (Commit)
git commit -m "Release v13.9.5: Calibrate Day 5 and Slide Board auto-crop coordinates"

# 4. ส่งโค้ดขึ้น GitHub
git push origin main
```

## 3. เช็กลิสต์ทดสอบหลังอัปเดตเสร็จ ✅

1. **แถบหัวเว็บ:** แสดงป้ายเวอร์ชัน **`v13.9.5`** สีชมพู-ม่วงอย่างชัดเจน
2. **ท่าบอร์ดสไลด์พิลาทิสทั้ง 4 ท่า (`day1`, `day2`, `day5`, `day6`):** ศีรษะเต็ม รางสไลด์ครบ และไม่ติดตัวหนังสือด้านขวา
3. **ท่าหลักวันที่ 5 (`Single-Leg Glute Bridge` และ `Fire Hydrants`):** เห็นปลายเท้าที่ยกขึ้นด้านบนครบและไม่ติดตัวหนังสือด้านขวา