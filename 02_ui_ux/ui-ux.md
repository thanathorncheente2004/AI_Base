# 02_ui_ux — Design System, Theme, Components และ UI States

## 1. Design System & Design Tokens
- **ห้ามฮาร์ดโค้ดค่าสี ระยะห่าง หรือฟอนต์:** ห้ามเขียน `#hex`, `rgb()` หรือเลข `px` สุ่ม ๆ ใน Component ตรง ๆ ให้เรียกผ่าน Design Tokens / CSS Variables หรือ Utility Class ของระบบเท่านั้น
- **แยก 2 ชั้นของ Token:**
  - **Primitive Tokens:** ค่าดิบ (เช่น `--blue-500`, `--space-4`)
  - **Semantic Tokens:** ค่าตามหน้าที่ (เช่น `--bg-surface`, `--text-primary`, `--border-subtle`, `--status-danger`) — ในโค้ด UI ให้ใช้ Semantic Tokens เป็นหลัก
- **ระบบสเกลที่ตายตัว:** ใช้สเกลระยะห่าง (เช่น 4px grid: `4, 8, 12, 16, 24, 32`) และสเกลขนาดตัวอักษร (`xs`, `sm`, `base`, `lg`, `xl`) ชุดเดียวทั้งโปรเจกต์

## 2. Theme & Dark Mode
- **คุมธีมผ่าน Attribute ระดับ Root:** ใช้ `data-theme="light|dark"` หรือคลาส `.dark` ที่แท็ก `<html>` และสลับค่าของ Semantic Tokens ทั้งหมดในจุดเดียว (ห้ามเขียน `isDark ? 'bg-black' : 'bg-white'` กระจายตาม Component)
- **กันหน้าจอกระพริบ (No Flash):** โหลดค่าธีมจาก `localStorage` หรือ `prefers-color-scheme` ด้วยสคริปต์ก่อน Render หน้าแรก
- **กติกาการออกแบบ Dark Mode:**
  - ห้ามใช้สีดำสนิท `#000000` เป็นพื้นหลังหลัก ให้ใช้เทาเข้มไล่ระดับความสูง (Elevation) แทน
  - รักษาระดับ Contrast ของข้อความ ขอบ (border), ตาราง, badge และ modal ให้ผ่านเกณฑ์ **WCAG AA (อย่างน้อย 4.5:1)** ทั้งสองโหมด

## 3. Component กลาง (Shared UI Components)
- **รวมศูนย์ UI พื้นฐาน:** เก็บ Component มาตรฐาน (เช่น `Button`, `Input`, `Modal`, `Table`, `Badge`, `Toast`) ไว้ในโฟลเดอร์กลางที่เดียว (เช่น `components/ui/` หรือ `shadcn/ui`) ตรวจของที่มีอยู่ก่อนสร้างใหม่ และห้ามสร้างปุ่มหรือกล่องข้อความซ้ำเองในหน้าฟีเจอร์
- **Props ที่คาดเดาได้:** ใช้ชื่อ Prop มาตรฐานเดียวกันทุกตัว เช่น `variant` (`primary | secondary | ghost | danger`), `size` (`sm | md | lg`), `isLoading`, `disabled`
- **ห้ามใส่ Business Logic ใน Component กลาง:** Component ใน `ui/` ต้องรับแค่ข้อมูลและส่ง Event กลับ (`onClick`, `onChange`) ห้ามยิง API หรือผูกกับ Domain เฉพาะเจาะจง
- **รองรับ Accessibility (a11y) พื้นฐาน:** ทุกปุ่ม/ฟอร์มต้องมี `label` หรือ `aria-label`, กด Tab เลื่อนโฟกัสได้ และมี Focus Ring ชัดเจน

## 4. Skeleton & UI States
ทุกหน้าจอหรือส่วนที่ดึงข้อมูล (Data Fetching) ต้องจัดการให้ครบทั้ง **5 สถานะ (States)** ห้ามปล่อยหน้าขาวหรือค้างเงียบ:

| สถานะ (State) | มาตรฐานการแสดงผล | ข้อห้าม |
| :--- | :--- | :--- |
| **1. Loading** | ใช้ Skeleton Screen ที่โครงสร้างและขนาดใกล้เคียงของจริง (ใช้ Spinner เฉพาะปุ่มกดหรือโหลดสั้น ๆ) | ห้ามปล่อยหน้าว่างเปล่า และห้ามเกิด Layout Shift (หน้าจอกระโดด) เมื่อข้อมูลมา |
| **2. Empty** | แสดงข้อความสั้น ๆ ว่ายังไม่มีข้อมูล + ปุ่ม Action ถัดไป (เช่น `"+ สร้างรายการแรก"`) | ห้ามแสดงตารางเปล่าโล่ง ๆ โดยไม่มีคำอธิบาย |
| **3. Error** | แสดงสาเหตุที่เข้าใจง่าย + ปุ่มลองใหม่ (`Retry`) | ห้ามโชว์ Raw Error / Stack Trace จากระบบให้ผู้ใช้เห็น |
| **4. Success / Data** | แสดงข้อมูลครบถ้วน รองรับข้อความยาวเกิน (`Truncate` / `Wrap`) ไม่ให้ล้นกรอบ | ห้ามสมมติว่าข้อมูลจะมีขนาดพอดีบรรทัดเสมอ |
| **5. Submitting / Disabled** | ล็อกปุ่มกดและแสดงสถานะกำลังบันทึกทันทีที่กด Submit | ห้ามปล่อยให้ผู้ใช้กดเบิ้ลจนยิง Request ซ้ำ |
