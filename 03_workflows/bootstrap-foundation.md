# Bootstrap & Foundation Protocol (ขั้นตอนวางรากฐานก่อนเริ่มฟีเจอร์)

ใช้เมื่อเริ่มโปรเจกต์ใหม่ หรือเมื่อโยน `AI_Base/` เข้าไปใน repo ที่โครงสร้าง/เครื่องมือยังไม่ครบ

## ลำดับการทำงานบังคับ (ห้ามข้ามไปเขียนฟีเจอร์ก่อนผ่านข้อ 1–3)

### ขั้นที่ 1: อ่านกฎและตรวจสภาพจริง (Audit Only — ห้ามแก้ไฟล์)
1. อ่านไฟล์ใน `AI_Base/` ตามลำดับ (`00_core` → `01_architecture` → `02_ui_ux` → `03_workflows` → `05_stacks/<preset>` → `06_project_init`)
2. ตรวจสอบของที่มีอยู่จริงใน repo:
   - โครงสร้างโฟลเดอร์ (`src/`, `client/`, `server/`, `shared/`, `docs/`)
   - Dependencies ใน `package.json` (หรือ `composer.json` ตาม preset)
   - Config หลัก (`tsconfig`, `vite`, `eslint/prettier`, `drizzle`, `wrangler`, `.gitignore`, `.env.example`)
3. สรุปเป็นรายการสั้น ๆ: **มีแล้ว / ยังขาด / ต้องอัปเดต**

### ขั้นที่ 2: เสนอแผนวางรากฐาน (รอผู้ใช้ยืนยัน)
- ห้ามติดตั้งแพ็กเกจใหม่, อัปเกรดเวอร์ชันใหญ่, หรือเขียนทับ config เดิมโดยไม่ได้รับอนุมัติ
- เสนอคำสั่งติดตั้ง + รายชื่อโฟลเดอร์/ไฟล์ฐานที่จะสร้าง โดยอ้างอิงตาม Stack Preset ที่เลือกเท่านั้น

### ขั้นที่ 3: สร้างรากฐาน (Scaffold Foundation)
เมื่อผู้ใช้อนุมัติ ให้ทำตามลำดับนี้:
1. สร้างโครงสร้างโฟลเดอร์ตาม `01_architecture/architecture.md`
2. ติดตั้งแพ็กเกจที่จำเป็นตาม Stack Preset (เช่น React/Vite, Hono, Zod, TanStack Query, Drizzle หรือ PHP/PDO setup)
3. ตั้งค่า Tooling พื้นฐาน: Typecheck, Linter, Formatter, `.env.example`, `.gitignore`
4. วางรากฐาน UI: Design Tokens (`@theme inline` หรือ CSS Variables), Light/Dark mode root attribute และ Shared UI (`components/ui/`)
5. สร้างไฟล์เอกสารตั้งต้น: คัดลอกแม่แบบจาก `06_project_init/` ไปไว้ใน `docs/` (เฉพาะเมื่อยังไม่มี)
6. รัน `typecheck` และ `build` ให้ผ่าน **0 error** ก่อนรายงานว่า "รากฐานพร้อมเริ่ม Slice แรก"

## ข้อห้ามระหว่าง Bootstrap
- ห้ามสร้างฟีเจอร์ธุรกิจหรือ mock หน้าจอเยอะ ๆ ปนในรอบวางรากฐาน
- ห้ามทับ `.env`, migration เก่า, หรือไฟล์ใน Protected Zones
