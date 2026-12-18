# 04_checklists — เช็กลิสต์คุมคุณภาพ (Kickoff / PR / Deploy)

## 1. เช็กลิสต์ก่อนเริ่มโปรเจกต์ (Project Kickoff Checklist)
ทำครั้งเดียวตอนขึ้น Repo ใหม่ เพื่อวางรางให้คนและ AI วิ่งได้ไม่หลุดกรอบ:
- **โครงสร้างโฟลเดอร์ & ขอบเขต:** แยกชั้น `client` / `server` / `shared` ชัดเจน วาง `AI_Base/` และไฟล์กฎกลาง (`AGENTS.md` / `CLAUDE.md` / `.clinerules` ตามเครื่องมือที่ใช้) ที่ Root
- **ตัวคุมคุณภาพอัตโนมัติ (Tooling):** ตั้งค่า Typecheck, Linter, Formatter และ Pre-commit hook (เช่น Husky / `lint-staged`) เรียบร้อย
- **การจัดการความลับ (Secrets):** มีไฟล์ `.env.example` ระบุตัวแปรครบ และใส่ `.env` (รวมไฟล์ secret local) ใน `.gitignore` แล้ว
- **ฐานข้อมูล & Migration:** เตรียมเครื่องมือรัน Migration และ Seed ข้อมูลจำลองสำหรับ Dev ได้ในคำสั่งเดียว
- **รากฐาน UI (Design System):** ตั้งค่า Design Tokens (สี, ฟอนต์, ระยะห่าง) และโครงสร้าง Light/Dark mode ไว้ตั้งแต่แรก
- **CI/CD พื้นฐาน:** ตั้งค่าให้รัน Build + Typecheck + Test อัตโนมัติทุกครั้งที่มีการเปิด Pull Request (PR)

## 2. เช็กลิสต์ก่อน Merge โค้ด (Pre-Merge / PR Checklist)
ใช้ตรวจทุกครั้งก่อนรวมโค้ดเข้า Branch หลัก (ทั้งโค้ดที่เขียนเองและที่ AI สร้าง):
- **ตรงตาม Scope:** แก้เฉพาะงานที่สั่ง ไม่มีโค้ดแถมหรือรีแฟกเตอร์ไฟล์นอกเรื่องปนมา
- **ไม่ข้ามเส้นแบ่ง (Boundaries):** ไม่มี Secret หลุดในโค้ด, ฝั่ง Client ไม่เรียก Logic ฝั่ง Server, และฝั่ง Server Validate Input ซ้ำเสมอ
- **ครบทุกสถานะ UI (5 States):** หน้าจอจัดการครบทั้ง Loading (Skeleton), Empty, Error (มีปุ่ม Retry), Data และ Disabled ตอนกดส่ง
- **Cache & Asset Freshness:** ไฟล์/พรีวิวที่อัปเดตซ้ำได้มี version/cache header ถูกต้อง ไม่ค้างของเก่า
- **ฐานข้อมูลปลอดภัย:** มีไฟล์ Migration รองรับการเปลี่ยนแปลง Schema และสร้าง Index ในคอลัมน์ที่ใช้ค้นหาบ่อยแล้ว
- **ตรวจ Diff ด้วยตาตัวเอง:** อ่านความเปลี่ยนแปลงทีละบรรทัด ไม่มี `console.log` ค้าง ไม่มีโค้ดตาย (Dead code)
- **ผ่านการตรวจอัตโนมัติ & หน้าจอ:** รัน `typecheck`, `lint`, `build` และ `test` ผ่านทั้งหมดโดยไม่มี Warning สำคัญค้าง พร้อมระบุจุดที่ตรวจหน้าจอจริงแล้วกับจุดที่ยังค้าง

## 3. เช็กลิสต์ก่อน Deploy ขึ้น Production (Pre-Deploy Checklist)
ใช้ตรวจก่อนปล่อยของขึ้นเซิร์ฟเวอร์จริง เพื่อป้องกันระบบล่มหรือข้อมูลพัง:
- **Environment Variables ครบ:** ตั้งค่า ENV บน Production ครบทุกตัวตาม `.env.example` (เช็กว่าไม่ได้ชี้ไปหา Dev/Staging DB)
- **แผนรับมือ Database Migration:** ตรวจสอบว่า Migration รันได้โดยไม่ทำตารางล็อกนาน มี Backup ล่าสุด และตรวจสอบความเข้ากันได้ย้อนกลับ (Backward Compatibility) หากต้อง Rollback โค้ด
- **ทดสอบ Build แบบ Production:** สั่งรัน Production Build ในเครื่อง/CI ผ่านฉลุย ไม่มี Error ซ่อนอยู่
- **ความปลอดภัย & สิทธิ์การเข้าถึง:** เช็ก CORS, Rate Limit, การตรวจสิทธิ์ (AuthZ) ของ API เส้นใหม่ และปิดโหมด Debug ทั้งหมด
- **ระบบเฝ้าระวัง (Monitoring & Logs):** ตั้งค่า Error Tracking (เช่น Sentry) และ Health Check endpoint พร้อมแจ้งเตือนเมื่อระบบมีปัญหา
- **แผนถอยกลับ (Rollback Plan):** รู้วิธีดึงระบบกลับไปเวอร์ชันก่อนหน้าได้ทันที (รวมขั้นตอน Smoke Test หลัง Deploy) หากปล่อยไปแล้วพบปัญหาร้ายแรง
- **เครื่องมือช่วยค้นบริบท (Optional):** หากโปรเจกต์ขนาดกลาง–ใหญ่ ให้อ้างอิง `AI_Base/03_workflows/graphify-optional.md` และตั้ง `.gitignore` สำหรับ output ของกราฟ
