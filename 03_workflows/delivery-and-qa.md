# Delivery, Verification & Task Flow

## Verification Before Done
- รัน `typecheck` และ `build` (รวม dry-run ของ runtime ถ้ามี) ให้ผ่าน 0 error ก่อนสรุปจบงาน
- ห้ามค้าง background dev server รอผู้ใช้; ลบข้อมูลเทสต์/ไฟล์ชั่วคราว และตรวจ `git status` ว่าไม่มี secret หรือ backup (`*.sql`, `.dev.vars`)

## Migration Order
1. แก้ schema + `shared/` -> generate migration -> อ่าน SQL ตรวจ `DROP`
2. ทดสอบ local ก่อนเสมอ
3. ถ้าต้อง deploy/apply remote: สำรองข้อมูลด้วยชื่อไฟล์ใหม่ -> ตรวจ migration history -> apply remote -> ค่อย commit/push

## Task Ownership & Submission Guard
- บังคับ prerequisite ของงาน (เช่น ต้องกดเริ่มงานก่อนแก้/ส่ง) ทั้ง UI และ service
- แนบ/สร้าง submission block มาตรฐานอัตโนมัติเมื่อขาด และล็อกสิทธิ์แก้ไข/ตรวจ/ลบไว้ที่ผู้สร้าง/ผู้รับผิดชอบตามกติกาฝั่ง server (ซ่อนปุ่มใน UI เป็นแค่ UX ไม่ใช่ security)
