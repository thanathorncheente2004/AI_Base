# Optional Skill: ui-ux-pro-max-skill (Design & UX Reference)

ใช้เป็นตัวช่วยออกแบบหน้าตา โครงสร้างหน้า และปรับปรุง UX สำหรับโปรเจกต์ใหม่หรือหน้าจอใหม่ (ไม่ใช่ข้อบังคับสำหรับงานแก้บั๊กหรือแก้ logic หลังบ้าน)

## เมื่อไหร่ควรใช้
- ช่วงร่าง `docs/04-design-brief.md` หรือออกแบบหน้าแรก/หน้า Dashboard ใหม่
- เมื่อต้องการทางเลือกเรื่อง layout, color palette, typography หรือ visual hierarchy
- ตอนรีวิวหน้าจอเพื่อปรับความอ่านง่าย (readability / contrast / spacing)

## ลำดับความสำคัญ (Priority Rule — ห้ามทับกฎกลาง)
1. **Project Spec / Design Tokens ของ repo ปัจจุบัน** ชนะเสมอ
2. **`AI_Base/02_ui_ux/ui-ux.md` และ `workspace-standards.md`** (ห้ามฮาร์ดโค้ดสี/px, 5 States, Dark Mode, ใช้ shared UI / shadcn/ui)
3. **`ui-ux-pro-max-skill`** ใช้เป็นแนวทางเสริมและแรงบันดาลใจเท่านั้น

## กติกาใช้งานร่วมกับ AI_Base
- ห้ามให้ skill สร้าง CSS แยกหรือเปลี่ยนไลบรารี UI กลางของโปรเจกต์โดยไม่ขออนุญาต
- ทุกไอเดียที่ได้จาก skill ต้องแปลงกลับมาใช้ **Semantic Tokens** และ **Shared Components** ของโปรเจกต์ก่อนลงโค้ดจริง
- ระบุให้ชัดใน prompt ว่าเป็นโหมด "ออกแบบ/เสนอแนวทาง" หรือ "ลงมือแก้โค้ด" เพื่อไม่ให้ AI แก้ไฟล์นอกขอบเขต
