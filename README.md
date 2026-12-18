# AI_Base — Starter Playbook for AI-Assisted Web Projects

วางโฟลเดอร์นี้ไว้ใน repo เพื่อใช้เป็นมาตรฐานกลางร่วมกันระหว่างคนและ AI Agent

## ไฟล์เสริมในชุด
- `02_ui_ux/workspace-standards.md` — Layout, 24h time, status highlight, Micro-interaction และ motion
- `02_ui_ux/ui-ux-pro-max-optional.md` — แนวทางเสริมตอนออกแบบหน้าใหม่
- `03_workflows/bootstrap-foundation.md` — Audit -> ขออนุมัติ -> Scaffold ก่อนเริ่มฟีเจอร์
- `03_workflows/delivery-and-qa.md` — Verification, migration order และ task guard
- `03_workflows/discovery-docs-playbook.md` — แม่แบบ 6 เอกสาร `docs/` + `CHANGE_LOG.md`
- `03_workflows/graphify-optional.md` — ตัวช่วยไล่ dependency สำหรับโปรเจกต์ใหญ่
- `06_project_init/docs-6-pack.template.md` — สรุปแม่แบบเปล่าสำหรับคัดลอกเข้า `docs/`

## ข้อควรระวัง
- ห้ามใส่ความลับ, `.env`, backup SQL หรือ spec ภายในที่เปิดเผยไม่ได้ลงใน repo ที่เป็น Public

## กติกาการใช้งาน
- อัปเดต `project-spec` ทุกครั้งที่เปลี่ยน Slice หรือเพิ่มข้อห้ามของโปรเจกต์
- ห้ามแก้ไฟล์ใน `00_core` – `05_stacks` กลางคันเพื่อแก้บั๊กเฉพาะโปรเจกต์ เว้นแต่ตั้งใจอัปเดต Playbook ทั้งชุด

## โครงสร้างโปรเจค
AI_Base/
├── 00_core/          # กฎกลางที่ใช้ทุกโปรเจค (ลำดับการทำงาน, สไตล์การเขียนโค้ด, ข้อห้าม)
├── 01_architecture/  # โครงสร้างโฟลเดอร์, การแยก Client/Server/Shared, มาตรฐาน API & DB
├── 02_ui_ux/         # Design System, Theme/Dark mode, Component กลาง, Skeleton & States
├── 03_workflows/     # วิธีสั่ง AI, การทำ Vertical Slice, การแก้บั๊กแบบไม่พังของเดิม
├── 04_checklists/    # เช็กลิสต์ก่อนเริ่มโปรเจค, ก่อน Merge, และก่อน Deploy
├── 05_stacks/        # Preset แยกตามสาย (เช่น React + Hono + Cloudflare, PHP + MySQL)
└── 06_project_init/  # เทมเพลตเปล่าสำหรับกรอก Spec / Schema / ไฟล์ห้ามแตะ ของแต่ละโปรเจค
