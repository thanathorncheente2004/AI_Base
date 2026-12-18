# AI_Base — Starter Playbook for AI-Assisted Web Projects

วางโฟลเดอร์นี้ไว้ใน repo เพื่อใช้เป็นมาตรฐานกลางร่วมกันระหว่างคนและ AI Agent

## ลำดับการอ่านสำหรับ AI
1. `00_core/rules.md` — กฎเหล็ก ข้อห้าม และรูปแบบรายงานหลังจบงาน
2. `01_architecture/architecture.md` — เส้นแบ่งชั้นข้อมูล มาตรฐาน API และ DB
3. `02_ui_ux/ui-ux.md` — Tokens, Dark Mode, Component กลาง และ 5 States
4. `03_workflows/workflows.md` — Plan -> Execute, Vertical Slice และ Safe Bug Fixing
5. `05_stacks/<preset>.md` — เลือกตามสแต็กของโปรเจกต์
6. `06_project_init/project-spec.template.md` — คัดลอกไปเป็นสเปกของงาน/Slice ปัจจุบัน
7. `04_checklists/checklists.md` — ตรวจก่อนเริ่มงาน ก่อน Merge และก่อน Deploy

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
