# Project Context & Boundaries: [ชื่อโปรเจกต์]

> **Stack Preset ที่ใช้:** `AI_Base/05_stacks/[react-hono-cloudflare.md | php-mysql.md]`  
> **Rule Entrypoint:** `[AGENTS.md / CLAUDE.md / .clinerules]`

## 1. ข้อมูลภาพรวม & Tech Stack
* **เป้าหมายระบบ:** [อธิบายสั้น ๆ 1-2 บรรทัด ว่าโปรเจกต์นี้ทำอะไร เพื่อใคร]
* **Frontend:** [เช่น React + Vite / Tailwind / shadcn/ui / TypeScript]
* **Backend / API:** [เช่น Hono on Cloudflare Workers / PHP 8.x]
* **Database / Storage:** [เช่น Cloudflare D1 + Drizzle / MySQL / R2]
* **คำสั่งรันตรวจสอบ (Verification Commands):**
  * Typecheck: `[เช่น npm run typecheck]`
  * Lint: `[เช่น npm run lint]`
  * Test: `[เช่น npm test]`
  * Build: `[เช่น npm run build]`

---

## 2. ไฟล์และโฟลเดอร์ห้ามแตะ (Do-Not-Touch / Protected Zones)
ห้าม AI หรือผู้พัฒนาแก้ไข/ลบไฟล์ในรายการนี้โดยไม่ได้รับอนุญาตเป็นลายลักษณ์อักษร:
* `/.env*` — ไฟล์เก็บค่าความลับและตัวแปรระบบ
* `/migrations/0001_*.sql` — [ระบุไฟล์ Migration เก่าที่รันขึ้น Production แล้ว ห้ามแก้ย้อนหลัง]
* `/src/core/auth/*` — [ระบุโมดูลแกนกลางที่เสถียรแล้ว เช่น ระบบยืนยันตัวตน / ระบบชำระเงิน]
* `/src/components/ui/*` — [ระบุ Component กลาง ห้ามแก้เพื่อรองรับเคสเฉพาะหน้าใดหน้าหนึ่ง]
* `[เพิ่ม path ไฟล์หรือโฟลเดอร์หวงห้ามของโปรเจกต์นี้...]`

---

## 3. สเปกฟีเจอร์ปัจจุบัน (Active Feature Spec)
*ส่วนนี้สำหรับเปลี่ยนอัปเดตทีละ Slice/งาน เพื่อจำกัด Scope ของรอบนั้น ๆ*

* **ชื่อฟีเจอร์ / Slice:** [เช่น ระบบสร้างวาระการประชุม - ขั้นตอนบันทึกข้อมูล]
* **User Story / เป้าหมาย:** [เมื่อผู้ใช้ทำอะไร -> ระบบต้องตอบสนองอย่างไร]
* **เงื่อนไขทางธุรกิจ (Business Rules):**
  * [กติกาที่ 1 เช่น ประธานเท่านั้นที่กดปิดวาระได้]
  * [กติกาที่ 2 เช่น เวลาสิ้นสุดต้องมากกว่าเวลาเริ่มต้น]
* **ขอบเขตที่ "ไม่ทำ" ในรอบนี้ (Out of Scope):**
  * [ระบุสิ่งที่จะยังไม่ทำเพื่อกันงานบานปลาย เช่น ยังไม่ทำระบบส่งอีเมลแจ้งเตือน]

---

## 4. โครงสร้างข้อมูลและ API (Schema & Contract)
*นิยามโครงสร้างให้ตรงกันทั้งฝั่ง Client, Server และ Database*

### 4.1 Database Schema (ตารางที่เกี่ยวข้อง)
* **ชื่อตาราง:** `[เช่น meetings]`
  * `id`: `[PK, UUID / INT AUTO_INCREMENT]`
  * `[ชื่อคอลัมน์]`: `[Data Type, Nullable?, Default, Index/FK]`
  * `created_at` / `updated_at`: `[TIMESTAMPTZ / DATETIME]`

### 4.2 API Endpoints
* **[METHOD] `/api/v1/[resource]`** — [อธิบายหน้าที่สั้น ๆ]
  * **สิทธิ์การเข้าถึง (Auth):** [Public / Role ที่ตรวจจากฝั่ง Server เท่านั้น]
  * **Request (Body / Query):**
    ```json
    {
      "field_name": "type (required/optional)"
    }
    ```
  * **Response (200/201):**
    ```json
    {
      "data": { "id": "..." }
    }
    ```
  * **Error Cases ที่ต้องดัก:** `[เช่น 400 ข้อมูลไม่ครบ, 403 ไม่มีสิทธิ์, 409 ข้อมูลซ้ำ]`
  * **Cache / Version Rule:** `[เช่น private, no-store หรือ ?v=version สำหรับไฟล์ที่อัปเดตซ้ำได้]`

---

## 5. เงื่อนไข UI & States เฉพาะหน้านี้
* **ตำแหน่งหน้าจอ / Route:** `[เช่น /meetings/create]`
* **การจัดการ 5 States:**
  * *Loading:* [ใช้ Skeleton แบบไหน]
  * *Empty:* [แสดงข้อความและปุ่มอะไรเมื่อไม่มีข้อมูล]
  * *Error:* [แสดงแจ้งเตือนจุดไหน]
  * *Success / Data:* [รองรับข้อความยาว/overflow หรือ table/card แบบไหน]
  * *Submitting / Disabled:* [ล็อกปุ่มและแสดงสถานะบันทึกอย่างไร กันกดเบิ้ล]
* **จุดที่ต้องระวังเป็นพิเศษ (Edge Cases):** [เช่น รองรับชื่อวาระยาวเกิน 200 ตัวอักษร, ไฟล์อัปเดตแล้วไม่ค้าง cache]
