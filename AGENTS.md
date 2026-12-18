# AGENTS.md

- **Foundation First:** หากโปรเจกต์ยังขาดโฟลเดอร์, แพ็กเกจ หรือ config ตาม Stack Preset ให้ทำตาม `AI_Base/03_workflows/bootstrap-foundation.md` (Audit -> ขออนุมัติ -> Scaffold) ให้ผ่านก่อนเริ่มเขียนฟีเจอร์เสมอ

อ่านตามลำดับก่อนแก้โค้ด:
1. `AI_Base/00_core/rules.md`
2. `AI_Base/01_architecture/architecture.md`
3. `AI_Base/02_ui_ux/ui-ux.md`, `AI_Base/02_ui_ux/workspace-standards.md` และ `AI_Base/02_ui_ux/micro-interactions.md`
4. `AI_Base/03_workflows/workflows.md`, `AI_Base/03_workflows/delivery-and-qa.md` และ `AI_Base/03_workflows/bootstrap-foundation.md`
5. `AI_Base/05_stacks/<preset>.md` (เช่น `react-hono-cloudflare.md` หรือ `php-mysql.md`)
6. Project Spec ของโปรเจกต์นี้ (คัดลอก `AI_Base/06_project_init/project-spec.template.md` ไปกรอกแยกตามงาน)

กฎสำคัญ: Plan ก่อนแก้, แก้เฉพาะ scope, ตรวจ diff, รัน typecheck + build ให้ผ่าน และรายงานตามจริง
