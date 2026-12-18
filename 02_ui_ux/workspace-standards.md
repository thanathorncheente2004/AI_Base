# Workspace Layout, Time, Status & Motion Standards

## Layout & Spacing
- หน้า workspace ใช้ความกว้างเต็มพื้นที่ (`w-full max-w-none space-y-6`); จำกัด `max-w-*` เฉพาะ auth/public, ฟอร์มตั้งค่าเดี่ยว หรือ modal
- ระยะมาตรฐาน: section `space-y-6`, กลุ่มเนื้อหา `space-y-4`, form field `space-y-1.5` / `space-y-4`, grid/card `gap-4`
- อย่าหั่น/ย่อ UI ตอน port หน้า (คง state, dialog, menu และ responsive breakpoint ให้ครบ)

## 24-Hour Time Standard
- แสดงและกรอกเวลาเป็น 24 ชั่วโมง (`00:00–23:59`) เสมอ (`hourCycle: 'h23'` หรือ helper กลาง) ห้ามปล่อยให้ locale แปลงเป็น AM/PM

## Task Status & Urgent Highlight
- สถานะยังไม่เริ่ม (`todo`) ใช้โทน `neutral` อ่อนเหมือนกันทุกหน้า (หลีกเลี่ยง `slate` ปน)
- งานค้างที่ด่วน / ใกล้ deadline / เลยกำหนด ใช้ highlight แบบไม่ขยับ layout (เช่น `::before` + `box-shadow`, ห้ามเปลี่ยน `transform`/size จน layout กระโดด) และมีตัวกรองจาก rule กลางชุดเดียว

## Motion System
- ใช้ token ระยะเวลา/easing ชุดเดียว และ animate เฉพาะ `transform`, `opacity`, สี/เงา (ห้าม `width`/`height`/`top`/`left`)
- เคารพ `@media (prefers-reduced-motion: reduce)` เสมอ และใช้ shimmer/skeleton แทนข้อความ `animate-pulse` โล่ง ๆ
