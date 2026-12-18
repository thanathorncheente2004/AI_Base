# 01_architecture — สถาปัตยกรรมและมาตรฐานข้อมูล

## 1. โครงสร้างโฟลเดอร์ (Folder Structure)
ใช้โครงสร้างแบบ Monorepo หรือแยกชั้นตาม Feature/Domain เป็นหลัก เพื่อลดการกระจายของไฟล์เมื่อโปรเจกต์โต:

root/
├── apps/                 # หรือใช้ src/client กับ src/server ในโปรเจกต์ขนาดเล็ก
│   ├── web/              # Frontend / UI ทั้งหมด
│   └── api/              # Backend / API / Worker ทั้งหมด
├── packages/             # หรือใช้ src/shared/
│   ├── types/            # DTOs, Request/Response interfaces, Enums
│   ├── schemas/          # Validation schemas (เช่น Zod) ที่ใช้ร่วมกัน
│   └── utils/            # Pure functions ที่ไม่ผูกกับ Browser หรือ Runtime/OS
├── docs/                 # สเปก API, ERD, กฎโปรเจกต์
└── .env.example          # ตัวอย่างตัวแปรระบบ (ห้ามใส่ค่าจริง)

กติกาตั้งชื่อไฟล์: เลือกใช้รูปแบบเดียวทั้งโปรเจกต์ (เช่น kebab-case.ts สำหรับไฟล์ทั่วไป และ PascalCase.tsx สำหรับ UI Component)
กติกาการจัดกลุ่ม: แยกโฟลเดอร์ตามฟีเจอร์ (เช่น features/meetings/, features/auth/) เป็นหลัก มากกว่าแยกตามชนิดไฟล์แบบกองรวมทั้งหมด

## 2. การแยก Client / Server / Shared (Layer Separation)
ชั้น (Layer)	หน้าที่หลัก	ข้อห้ามเด็ดขาด (Strict Boundaries)
Client	แสดงผล UI, จัดการ State หน้าจอ, ตรวจสอบเบื้องต้นเพื่อ UX	ห้ามต่อ DB ตรง, ห้ามเก็บ Secret/API Key, ห้าม import โค้ดฝั่ง Server, ห้ามใช้ Role จากฝั่ง Client เป็นแหล่งความจริง
Server	ตรวจสิทธิ์ (AuthN/AuthZ), รัน Business Logic, คุม Transaction และต่อ DB	ห้ามเชื่อข้อมูลจาก Client 100% (ต้อง Validate ซ้ำเสมอ), ห้ามผูกติดกับ UI
Shared	Type definitions, Validation schema, Constants, Pure helper	ห้ามมี process.env, ห้ามมี window/document, ห้ามมี DB client หรือ Secret

## 3. มาตรฐาน API (API Standards)
รูปแบบเส้นทาง (RESTful & Plural): ใช้คำนามพหูพจน์และตัวพิมพ์เล็กคั่นด้วยขีดกลาง เช่น GET /api/v1/meetings, POST /api/v1/meetings/:id/agendas
โครงสร้าง Response มาตรฐานเดียวทั้งระบบ:
- สำเร็จ: { "data": ..., "meta": { "page": 1, "total": 20 } }
- ผิดพลาด: { "error": { "code": "VALIDATION_ERROR", "message": "...", "details": [...] } }
HTTP Status Code: 200 (สำเร็จ), 201 (สร้างใหม่), 400 (ข้อมูลผิด), 401 (ยังไม่ล็อกอิน), 403 (ไม่มีสิทธิ์), 404 (ไม่พบข้อมูล), 409 (ข้อมูลซ้ำ/ขัดแย้ง), 500 (ระบบพัง)
การแบ่งหน้าและการกรอง: รายการแบบลิสต์ต้องรองรับ pagination (page, limit) เสมอ ห้าม SELECT * ส่งกลับทั้งหมดโดยไม่จำกัดจำนวน
ไฟล์และ Cache: ไฟล์ที่อัปเดตซ้ำได้ต้องมี version/cache-busting และกำหนด Cache header ให้สอดคล้องกับระดับความลับ

## 4. มาตรฐานฐานข้อมูล (Database Standards)
การตั้งชื่อ (Naming):
- ชื่อตารางและคอลัมน์ใช้ snake_case ทั้งหมด (ตารางเป็นพหูพจน์ เช่น meeting_agendas, คอลัมน์เป็นเอกพจน์ เช่น created_at)
- Primary Key ใช้ id และ Foreign Key ใช้ <ชื่อตารางเอกพจน์>_id (เช่น meeting_id)
- คอลัมน์พื้นฐานของตารางหลัก: id, created_at, updated_at (เก็บเป็น UTC / TIMESTAMPTZ เสมอ) และ deleted_at หากใช้ Soft Delete
Migrations: ห้ามแก้ Schema บนฐานข้อมูลจริงด้วยมือโดยตรง ทุกการเปลี่ยนแปลงต้องผ่านไฟล์ Migration ที่เก็บใน Git และมีแผน rollback หรือ forward-fix ชัดเจน
ประสิทธิภาพและความปลอดภัย:
- สร้าง Index ให้ Foreign Key และคอลัมน์ที่ใช้ WHERE / ORDER BY บ่อย ๆ
- กำหนด Unique / Foreign Key constraint ให้สอดคล้องกับกติกาข้อมูล
- งานที่แก้หลายตารางพร้อมกันต้องครอบด้วย Transaction เสมอ
- ใช้ Parameterized Query / ORM เท่านั้น ห้ามต่อ String เป็น SQL ตรง ๆ