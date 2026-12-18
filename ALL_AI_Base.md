### SOURCE: 00_core/rules.md
### DIRECTORY: C:/เรียน/AI_Base/00_core
---
# 00_core — กฎกลางของโปรเจกต์

## 1. ลำดับการทำงาน (Workflow)
1. อ่านและหาบริบทก่อน: สำรวจโครงสร้างโปรเจกต์ ไฟล์ที่เกี่ยวข้อง convention เดิม และ schema/ตารางที่มีอยู่ก่อนเริ่มแก้
2. สรุปความเข้าใจ & วางแผนสั้น ๆ: ระบุขอบเขตงาน จุดที่ยังไม่ชัดให้ถามก่อน และแยกแผนเป็นขั้นย่อย (ไฟล์ไหนกระทบอะไรบ้าง)
3. แก้เฉพาะจุดที่สั่ง: จำกัดการเปลี่ยนโค้ดให้อยู่ใน scope ของงานนั้น ๆ
4. ตรวจ diff และรันเช็ก: ดูความต่างของโค้ดทีละบรรทัด รัน typecheck/build, linter/formatter และเทสต์ให้ผ่านจริงก่อนสรุปว่าเสร็จ
5. Commit และรับผิดชอบ: แยก commit ให้ชัดเจนตามงาน และผู้ส่ง PR / ผู้สั่งรันต้องตรวจทานเองเสมอ

## 2. สไตล์การเขียนโค้ด (Coding Style)
- เรียบ ชัด ตรงไปตรงมา: เน้นอ่านง่ายและดูแลต่อได้มากกว่าความซับซ้อนหรือท่าทางหวือหวา
- ตั้งชื่อสื่อความหมาย: ตัวแปร ฟังก์ชัน และไฟล์ต้องบอกหน้าที่ได้ทันที ใช้รูปแบบเดียวทั้งโปรเจกต์
- แยกหน้าที่ชัดเจน (Modular): แบ่ง logic ที่ใช้ซ้ำหรือซับซ้อนออกเป็นชิ้นเล็ก ๆ ไม่ยัดทุกอย่างไว้ในฟังก์ชันเดียว
- ใช้ของเดิมก่อนสร้างใหม่: ตรวจ component, hook, helper และ type ที่มีอยู่แล้วก่อนสร้างซ้ำ
- ใช้มาตรฐานอัตโนมัติ: ให้ linter และ formatter เป็นตัวคุมการจัดย่อหน้า/สไตล์แทนการเถียงกันเอง
- จัดการ error ให้มีทิศทาง: ดักข้อผิดพลาดให้รู้สาเหตุและไม่ล้มเงียบ ๆ พร้อมคอมเมนต์เฉพาะจุดที่อธิบาย "ทำไม" ไม่ใช่ "ทำอะไร"

## 3. ข้อห้าม (Hard Rules)
- ห้ามเดาแล้วแก้เลย: ถ้า requirement, edge case หรือสิทธิ์/role ไม่ชัด ให้ถามหรือระบุสมมติฐานก่อนลงมือ
- ห้ามแก้เกินสั่ง / รีแฟกเตอร์ลามทุ่ง: ไม่แก้ไฟล์อื่น แก้ชื่อ หรือจัดโครงสร้างนอกขอบเขตงานโดยไม่จำเป็น
- ห้ามทำเรื่องง่ายให้ซับซ้อนเกินไป: ไม่สร้าง abstraction, wrapper หรือ dependency ใหม่ถ้างานเดิมแก้ได้สั้นกว่า
- ห้ามเอาความลับขึ้นโค้ดหรือส่งออกนอกระบบ: ห้ามฮาร์ดโค้ด API key, token, password หรือ connection string และระวังไฟล์ลับเวลาใช้เครื่องมือช่วยเขียน
- ห้ามฮาร์ดโค้ด UI/ค่าคงที่: ใช้คอมโพเนนต์สำเร็จรูป/ชุด UI ของโปรเจคก่อน (ถ้าไม่มีให้ถามว่ามีอยู่ไหมหรือแนะนำตัวที่ลงตัว) ส่วน URL, role, limit, timeout และสถานะให้ดึงจาก config/env/shared constants
- ห้ามแตะจุดเสี่ยงโดยไม่แจ้ง: ห้ามเปลี่ยน auth/permission guard หรือ cache policy แบบเงียบ ๆ

## 4. รูปแบบรายงานหลังจบงาน
- สรุปไฟล์ที่แก้ + จุดที่ตั้งใจไม่แก้
- ผลรันจริง (typecheck / build / lint / test) และจุดที่ยังไม่ได้ตรวจหน้าจอจริง


---

### SOURCE: 01_architecture/architecture.md
### DIRECTORY: C:/เรียน/AI_Base/01_architecture
---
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

---

### SOURCE: 02_ui_ux/micro-interactions.md
### DIRECTORY: C:/เรียน/AI_Base/02_ui_ux
---
# 02_ui_ux — Micro-interactions Catalog & Guardrails

มาตรฐาน Micro-interaction สำหรับใช้ร่วมกับ `ui-ux.md` และ `workspace-standards.md` เพื่อเพิ่มความลื่นไหลโดยไม่ทำลายความเร็ว ความชัดเจน หรือ Layout

## หลักการกลาง (ห้ามละเมิด)
- **GPU-first เสมอ:** ใช้ `transform` และ `opacity` (เสริมสี/เงา/border ได้) ห้าม animate `width`, `height`, `top`, `left` หรือทำให้ layout ขยับโดยไม่ตั้งใจ
- **เคารพ `prefers-reduced-motion`:** เมื่อผู้ใช้เปิด reduced motion ให้ตัดการเคลื่อนไหว/เด้ง/สั่น/confetti เหลือเพียงการเปลี่ยนสถานะแบบทันทีหรือ fade สั้นมาก
- **ไม่แย่งซีนข้อมูลสำคัญ:** ในหน้าทำงาน/ตาราง/ฟอร์มหนัก ให้เลือกใช้แบบสุภาพ ไม่ใส่ tilt/confetti ซ้ำซ้อน
- **ต้องคู่กับ Logic จริง:** เช่น Button loading ต้อง `disabled` กันกดเบิ้ล, Optimistic UI ต้องมี rollback เมื่อ API พลาด

---

## 1. การกดปุ่มและควบคุม (Buttons & Controls)
| ชื่อ Micro-interaction | หน้าที่ / ช่วงเวลาที่ใช้ | ระดับ | กติกาเพิ่มเติม |
| :--- | :--- | :--- | :--- |
| **Hover Lift / Scale** | ชี้เมาส์แล้วปุ่มลอยขึ้นหรือขยายเล็กน้อย บอกว่ากดได้ | แนะนำ | ยกเบา ๆ (เช่น 1–2px) ไม่ดันปุ่มข้างเคียง |
| **Press / Tactile Feedback** | กดลงแล้วปุ่มยุบตัวเล็กน้อย เหมือนกดปุ่มจริง | แนะนำ | คืนสภาพทันทีเมื่อปล่อย |
| **Ripple Effect** | วงคลื่นกระจายจากจุดสัมผัส | Optional | ใช้เฉพาะปุ่มหลัก/เอฟเฟกต์ที่เข้ากับธีม ไม่ใช้กับทุกปุ่มในตาราง |
| **Toggle Switch Morph** | สวิตช์เลื่อนพร้อมเปลี่ยนสีและไอคอนนุ่มนวล | แนะนำ | ต้องมี `aria-checked` และสถานะ focus ชัด |
| **Animated Checkbox / Radio** | ติ๊กแล้วเส้น SVG วาดตัวเองขึ้นมา | แนะนำ | ใช้กับ checkbox/radio หลัก ไม่หน่วงตอนติ๊กหลายแถว |
| **Button Loading State** | กดแล้วเปลี่ยนเป็น spinner พร้อมล็อกปุ่มกันกดซ้ำ | บังคับ | กัน double-submit ทั้ง UI และฝั่งรับคำสั่ง |
| **Copy-to-Clipboard Feedback** | กดคัดลอกแล้วเปลี่ยนเป็นเครื่องหมายถูก + `Copied!` ชั่วคราว | แนะนำ | คืนกลับสู่สถานะเดิมอัตโนมัติ (เช่น 1.5–2 วิ) |

## 2. ฟอร์มและการกรอกข้อมูล (Forms & Inputs)
| ชื่อ Micro-interaction | หน้าที่ / ช่วงเวลาที่ใช้ | ระดับ | กติกาเพิ่มเติม |
| :--- | :--- | :--- | :--- |
| **Floating Label** | พิมพ์แล้ว label ลอยขึ้นขอบบนของช่องกรอก | Optional | กันชนกับค่า autofill ของ browser |
| **Focus Ring / Border Glow** | โฟกัสแล้วขอบสว่างหรือมี focus ring ชัด | บังคับ | ห้ามลบ focus ring ทิ้งโดยไม่มีตัวแทน |
| **Inline Validation** | ตรวจความถูกต้องทันทีที่ blur/พิมพ์เสร็จ พร้อมไอคอน | แนะนำ | มีข้อความบอกวิธีแก้ ไม่พึ่งสีอย่างเดียว |
| **Error Shake** | กรอกผิดแล้วช่อง/กล่องสั่นซ้าย-ขวาเบา ๆ | แนะนำ | สั้นและเบา ไม่รบกวนผู้ใช้ที่อ่าน error |
| **Password Strength Meter** | แถบสีและข้อความเปลี่ยนตามความแข็งแรงของรหัสผ่าน | Optional | ใช้กับหน้าสมัคร/เปลี่ยนรหัสผ่าน |
| **Character Counter** | ตัวเลขจำนวนตัวอักษรและเปลี่ยนสีเมื่อใกล้เต็ม | แนะนำ | แสดงเมื่อมี limit ชัดเจน |
| **Auto-Expanding Textarea** | ยืดความสูงตามบรรทัดที่พิมพ์อัตโนมัติ | แนะนำ | กำหนด `max-height` แล้วให้ scroll ภายใน |

## 3. การโหลดและรอคอย (Loading & Progress)
| ชื่อ Micro-interaction | หน้าที่ / ช่วงเวลาที่ใช้ | ระดับ | กติกาเพิ่มเติม |
| :--- | :--- | :--- | :--- |
| **Skeleton Screen / Shimmer** | โครงร่างเทาวิ่งแสงระหว่างรอข้อมูล | บังคับ | ขนาดใกล้เคียงของจริง ลด Layout Shift |
| **Determinate Progress Bar** | แถบเปอร์เซ็นต์วิ่งตามความคืบหน้าจริง (เช่น อัปโหลด/รวมไฟล์) | แนะนำ | ห้ามหลอกเปอร์เซ็นต์ค้างที่ 99% นานเกินไป |
| **Pull-to-Refresh** | ลากลงแล้วหมุนดึงข้อมูลใหม่ | Optional | ระวังชนกับ gesture ของ browser/SPA |
| **Optimistic UI** | อัปเดตผลทันทีก่อนรอ server ตอบ | Optional | ต้องมี rollback + toast แจ้งเมื่อล้มเหลว |
| **Stepper / Multi-step Indicator** | แถบขั้นตอนขยับเปลี่ยนสถานะเมื่อกดถัดไป | แนะนำ | กดย้อนดู/กลับขั้นตอนก่อนหน้าได้ตามสิทธิ์ |

## 4. การนำทางและการเลื่อนหน้าจอ (Navigation & Scroll)
| ชื่อ Micro-interaction | หน้าที่ / ช่วงเวลาที่ใช้ | ระดับ | กติกาเพิ่มเติม |
| :--- | :--- | :--- | :--- |
| **Active Tab Indicator** | เส้นใต้หรือ pill เลื่อนตามแท็บที่เลือก | แนะนำ | รองรับ keyboard arrow navigation |
| **Sticky Shrinking Header** | เลื่อนลงแล้วแถบเมนูหดเล็กลง | Optional | ไม่บังปุ่มสำคัญหรือ breadcrumb |
| **Scroll Progress Bar** | เส้นบางด้านบนยาวตามระยะการอ่าน | Optional | เหมาะกับบทความ/เอกสารยาว |
| **Accordion Expand / Collapse** | กาง/หุบเนื้อหาพร้อมลูกศรหมุนกลับด้าน | แนะนำ | ใช้ `grid-template-rows` หรือ transition ที่ไม่กระตุก |
| **Breadcrumb / Menu Hover Reveal** | ชี้แล้วเมนูย่อยเลื่อน/จางเข้ามา | แนะนำ | เผื่อ hover intent กันเมนูเด้งปิดตอนลากเมาส์ |

## 5. การแจ้งเตือนและสถานะระบบ (Notifications & System Feedback)
| ชื่อ Micro-interaction | หน้าที่ / ช่วงเวลาที่ใช้ | ระดับ | กติกาเพิ่มเติม |
| :--- | :--- | :--- | :--- |
| **Toast Notification** | กล่องแจ้งเตือนมุมจอแล้วจางหายไป | แนะนำ | ไม่ซ้อนทับปุ่ม submit หลัก |
| **Undo Toast** | แจ้งเตือนหลังลบพร้อมปุ่มเลิกทำและนับถอยหลัง | แนะนำ | ผูกกับ soft-delete / action ที่ย้อนได้จริง |
| **Notification Badge Pulse** | จุดแจ้งเตือนกระเพื่อมเบา ๆ ดึงสายตา | Optional | หยุดกระพริบเมื่ออ่านแล้วหรือลดความถี่ |
| **Confetti / Celebration Burst** | เอฟเฟกต์ฉลองเมื่อจบงาน/milestone สำคัญ | Optional | ใช้เฉพาะจังหวะพิเศษ ห้ามใช้ซ้ำทุกคลิก |
| **Empty State Illustration** | ภาพประกอบขยับเบา ๆ + ปุ่มเริ่มใช้งาน | บังคับ | ต้องมีคำอธิบายและ action ถัดไปเสมอ |

## 6. การจัดการรายการและไฟล์ (Lists, Cards & Files)
| ชื่อ Micro-interaction | หน้าที่ / ช่วงเวลาที่ใช้ | ระดับ | กติกาเพิ่มเติม |
| :--- | :--- | :--- | :--- |
| **Drag-and-Drop Reorder** | ลากการ์ดสลับลำดับแล้วรายการอื่นหลบทาง | แนะนำ | รองรับ keyboard/ปุ่มเลื่อนสำรองถ้าจำเป็น |
| **Swipe-to-Action** | ปัดซ้าย/ขวาเพื่อเผยปุ่มลบหรือปักหมุด | Optional | เน้นจอสัมผัส ไม่บังคับบน desktop |
| **Drag-and-Drop File Zone** | ลากไฟล์มาวางแล้วเส้นประเปลี่ยนสีและขยายรับ | แนะนำ | แสดงนามสกุล/ขนาดที่รองรับและสถานะอัปโหลด |
| **Image Zoom on Hover** | ชี้รูปแล้วซูมเข้าในกรอบเดิม | Optional | ต้องมี `overflow-hidden` คุมกรอบ |
| **Card Tilt / Parallax** | เอียงตามมุมเมาส์เล็กน้อย | Optional | ห้ามใช้กับ board งาน/ตาราง/ฟอร์ม |

## 7. ส่วนที่เพิ่มให้ครบทุกจุดของเว็บยุคนี้ (Additions)
| ชื่อ Micro-interaction | หน้าที่ / ช่วงเวลาที่ใช้ | ระดับ | กติกาเพิ่มเติม |
| :--- | :--- | :--- | :--- |
| **Modal / Drawer / Popover Enter-Exit** | เปิด-ปิดแบบ fade + scale/slide เบา ๆ | บังคับ | ล็อก focus ภายในและปิดด้วย `Esc` ได้ |
| **Table Row Highlight & Inline Edit** | ไฮไลต์แถวที่ hover/เลือก และสลับโหมดแก้เฉพาะช่อง | แนะนำ | กด `Enter` บันทึก / `Esc` ยกเลิก และกันกดซ้ำ |
| **Download / Export Progress Feedback** | แสดงสถานะกำลังสร้าง/รวมไฟล์ (เช่น PDF) ก่อนดาวน์โหลด | แนะนำ | มีปุ่มยกเลิกหรือแจ้ง error ชัดเจนเมื่อล้มเหลว |
| **Offline / Reconnected Banner** | แถบแจ้งเตือนเมื่อเน็ตหลุดหรือกลับมาเชื่อมต่อแล้ว | Optional | เหมาะกับเว็บแอปที่ทำงานต่อเนื่อง |


---

### SOURCE: 02_ui_ux/ui-ux-pro-max-optional.md
### DIRECTORY: C:/เรียน/AI_Base/02_ui_ux
---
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


---

### SOURCE: 02_ui_ux/ui-ux.md
### DIRECTORY: C:/เรียน/AI_Base/02_ui_ux
---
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


---

### SOURCE: 02_ui_ux/workspace-standards.md
### DIRECTORY: C:/เรียน/AI_Base/02_ui_ux
---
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


---

### SOURCE: 03_workflows/bootstrap-foundation.md
### DIRECTORY: C:/เรียน/AI_Base/03_workflows
---
# Bootstrap & Foundation Protocol (ขั้นตอนวางรากฐานก่อนเริ่มฟีเจอร์)

ใช้เมื่อเริ่มโปรเจกต์ใหม่ หรือเมื่อโยน `AI_Base/` เข้าไปใน repo ที่โครงสร้าง/เครื่องมือยังไม่ครบ

## ลำดับการทำงานบังคับ (ห้ามข้ามไปเขียนฟีเจอร์ก่อนผ่านข้อ 1–3)

### ขั้นที่ 1: อ่านกฎและตรวจสภาพจริง (Audit Only — ห้ามแก้ไฟล์)
1. อ่านไฟล์ใน `AI_Base/` ตามลำดับ (`00_core` → `01_architecture` → `02_ui_ux` → `03_workflows` → `05_stacks/<preset>` → `06_project_init`)
2. ตรวจสอบของที่มีอยู่จริงใน repo:
   - โครงสร้างโฟลเดอร์ (`src/`, `client/`, `server/`, `shared/`, `docs/`)
   - Dependencies ใน `package.json` (หรือ `composer.json` ตาม preset)
   - Config หลัก (`tsconfig`, `vite`, `eslint/prettier`, `drizzle`, `wrangler`, `.gitignore`, `.env.example`)
3. สรุปเป็นรายการสั้น ๆ: **มีแล้ว / ยังขาด / ต้องอัปเดต**

### ขั้นที่ 2: เสนอแผนวางรากฐาน (รอผู้ใช้ยืนยัน)
- ห้ามติดตั้งแพ็กเกจใหม่, อัปเกรดเวอร์ชันใหญ่, หรือเขียนทับ config เดิมโดยไม่ได้รับอนุมัติ
- เสนอคำสั่งติดตั้ง + รายชื่อโฟลเดอร์/ไฟล์ฐานที่จะสร้าง โดยอ้างอิงตาม Stack Preset ที่เลือกเท่านั้น

### ขั้นที่ 3: สร้างรากฐาน (Scaffold Foundation)
เมื่อผู้ใช้อนุมัติ ให้ทำตามลำดับนี้:
1. สร้างโครงสร้างโฟลเดอร์ตาม `01_architecture/architecture.md`
2. ติดตั้งแพ็กเกจที่จำเป็นตาม Stack Preset (เช่น React/Vite, Hono, Zod, TanStack Query, Drizzle หรือ PHP/PDO setup)
3. ตั้งค่า Tooling พื้นฐาน: Typecheck, Linter, Formatter, `.env.example`, `.gitignore`
4. วางรากฐาน UI: Design Tokens (`@theme inline` หรือ CSS Variables), Light/Dark mode root attribute และ Shared UI (`components/ui/`)
5. สร้างไฟล์เอกสารตั้งต้น: คัดลอกแม่แบบจาก `06_project_init/` ไปไว้ใน `docs/` (เฉพาะเมื่อยังไม่มี)
6. รัน `typecheck` และ `build` ให้ผ่าน **0 error** ก่อนรายงานว่า "รากฐานพร้อมเริ่ม Slice แรก"

## ข้อห้ามระหว่าง Bootstrap
- ห้ามสร้างฟีเจอร์ธุรกิจหรือ mock หน้าจอเยอะ ๆ ปนในรอบวางรากฐาน
- ห้ามทับ `.env`, migration เก่า, หรือไฟล์ใน Protected Zones


---

### SOURCE: 03_workflows/delivery-and-qa.md
### DIRECTORY: C:/เรียน/AI_Base/03_workflows
---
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


---

### SOURCE: 03_workflows/discovery-docs-playbook.md
### DIRECTORY: C:/เรียน/AI_Base/03_workflows
---
# Discovery Docs Playbook (`docs/` 6 ไฟล์ + กติกาอัปเดตตามงาน)

ใช้สำหรับช่วงเริ่มต้นโปรเจกต์และอัปเดตต่อเนื่องเมื่อโจทย์เปลี่ยน โดยเขียนเป็นภาษาไทยง่าย ๆ ที่เจ้าของธุรกิจอ่านเข้าใจ

## กติกาการเขียนและอัปเดต (ห้ามละเมิด)
1. **ยึดเฉพาะข้อมูลในโจทย์:** ถ้าโจทย์ไม่ได้ระบุ ให้เขียนเป็นข้อสมมติและติดป้าย `[ต้องถามเจ้าของ]` เสมอ
2. **อัปเดตตามงานเรื่อย ๆ:** เมื่อโจทย์เปลี่ยน ให้จดใน `docs/CHANGE_LOG.md` ก่อน แล้วค่อยอัปเดตเฉพาะไฟล์ 1–6 ที่กระทบ
3. **แยกไฟล์จริงในโปรเจกต์:** ตอนใช้งานจริงให้แตก 6 ไฟล์ด้านล่างลงโฟลเดอร์ `docs/` ของโปรเจกต์นั้น ๆ

---

## ไฟล์ที่ 1: `docs/01-prd.md` — Product Requirement Document
- **ภาพรวมธุรกิจและเป้าหมาย:** [สรุปจากโจทย์] `[ต้องถามเจ้าของ]`
- **กลุ่มผู้ใช้หลัก:** [ระบุบทบาท เช่น เจ้าของกิจการ, พนักงาน, ลูกค้า] `[ต้องถามเจ้าของ]`
- **ฟีเจอร์ทีละรายการ (เรียงลำดับความสำคัญ):**
  - **ฟีเจอร์ที่ 1:** [ทำอะไรได้บ้าง / ได้ผลลัพธ์อะไร] `[ต้องถามเจ้าของ]`
  - **ฟีเจอร์ที่ 2:** [ทำอะไรได้บ้าง / ได้ผลลัพธ์อะไร] `[ต้องถามเจ้าของ]`
- **สิ่งที่ไม่ทำในรอบนี้ (Out of Scope):** [ระบุขอบเขตที่ตัดออกก่อน] `[ต้องถามเจ้าของ]`
- **คำถามที่ค้างอยู่:** [รวมรายการ `[ต้องถามเจ้าของ]` ทั้งหมด]

---

## ไฟล์ที่ 2: `docs/02-trd.md` — Technical Requirement Document
- **เครื่องมือ/เทคโนโลยีที่เลือก:** [ระบุชื่อ] `[ต้องถามเจ้าของ]`
- **เหตุผลที่เลือก:** [เน้นความง่ายในการดูแล ต้นทุน และความเข้ากันได้กับทีม] `[ต้องถามเจ้าของ]`
- **ข้อจำกัดและความปลอดภัยพื้นฐาน:** [การเก็บข้อมูลลับ, สิทธิ์การเข้าถึง, การสำรองข้อมูล] `[ต้องถามเจ้าของ]`
- **ทางเลือกอื่นที่ไม่ได้เลือก (และเหตุผล):** [สรุปสั้น ๆ] `[ต้องถามเจ้าของ]`

---

## ไฟล์ที่ 3: `docs/03-app-flow.md` — App Flow
- **จุดเริ่มต้น (Entry Point):** [ลูกค้า/ผู้ใช้เข้ามาจากช่องทางไหน] `[ต้องถามเจ้าของ]`
- **เส้นทางทีละหน้า:**
  1. [หน้าแรก] -> กด [ปุ่ม/ลิงก์] -> ไป [หน้าถัดไป] `[ต้องถามเจ้าของ]`
  2. [เงื่อนไขพิเศษ / กรณีปฏิเสธ / กรณีไม่สำเร็จ] `[ต้องถามเจ้าของ]`
- **จุดจบของ Flow (Success / Exit):** [หน้าขอบคุณ, แดชบอร์ด, หรือการส่งต่อทีมงาน] `[ต้องถามเจ้าของ]`

---

## ไฟล์ที่ 4: `docs/04-design-brief.md` — Design Brief
- **โทนสีและอารมณ์ของแบรนด์:** [เช่น สุภาพ ทันสมัย อ่านง่าย] `[ต้องถามเจ้าของ]`
- **ฟอนต์และการอ่าน:** [ฟอนต์หลัก, ขนาดตัวอักษร, รองรับภาษาไทย/ตัวเลขชัดเจน] `[ต้องถามเจ้าของ]`
- **หน้าตาแต่ละหน้า (สรุปแบบไม่ลงโค้ด):**
  - [หน้าหลัก / รายการ / ฟอร์ม / รายละเอียด]: [ควรมีองค์ประกอบอะไรบ้าง] `[ต้องถามเจ้าของ]`
- **โหมดการแสดงผล:** [Light / Dark / Responsive มือถือ-คอมพิวเตอร์] `[ต้องถามเจ้าของ]`

---

## ไฟล์ที่ 5: `docs/05-backend-schema.md` — Backend Schema (มุมธุรกิจ & สิทธิ์)
- **รายการข้อมูลที่ต้องเก็บ:**
  - [เช่น ผู้ใช้, คำสั่งซื้อ, เอกสาร, รายการงาน]: เก็บฟิลด์สำคัญอะไรบ้าง `[ต้องถามเจ้าของ]`
- **ความสัมพันธ์แบบเข้าใจง่าย:** [เช่น 1 คนมีหลายรายการ] `[ต้องถามเจ้าของ]`
- **ตารางสิทธิ์ (ใครเห็น/แก้/ลบอะไรได้บ้าง):**
  | บทบาท | ดูข้อมูล | สร้าง/แก้ | ลบ/อนุมัติ | หมายเหตุ |
  | :--- | :--- | :--- | :--- | :--- |
  | [ต้องถามเจ้าของ] | - | - | - | - |

---

## ไฟล์ที่ 6: `docs/06-implementation-plan.md` — Implementation Plan
- **เฟส 1 (ฐานระบบ & หน้าหลัก):** [ทำอะไรก่อน] `[ต้องถามเจ้าของ]`
- **เฟส 2 (ฟีเจอร์หลักที่สร้างรายได้/แก้ปัญหาตรงจุด):** [ทำอะไรต่อ] `[ต้องถามเจ้าของ]`
- **เฟส 3 (เชื่อมระบบเพิ่ม / ปรับปรุง / ตรวจรับ):** [ทำอะไรปิดท้าย] `[ต้องถามเจ้าของ]`
- **เกณฑ์ตรวจรับแต่ละเฟส:** [สิ่งที่ต้องกดใช้งานได้จริงก่อนจ่าย/ปิดเฟส] `[ต้องถามเจ้าของ]`

---

## ไฟล์เสริมสำหรับอัปเดตตามงาน: `docs/CHANGE_LOG.md`
| วันที่ | หัวข้อที่เปลี่ยน | สรุปการเปลี่ยนแปลง | ไฟล์ `docs/` ที่กระทบ | สถานะ |
| :--- | :--- | :--- | :--- | :--- |
| [YYYY-MM-DD] | [ชื่อเรื่อง] | [โจทย์ใหม่ / ข้อสรุป] | `01`, `03`, `05` | `[ต้องถามเจ้าของ / รออัปเดต / เสร็จแล้ว]` |


---

### SOURCE: 03_workflows/graphify-optional.md
### DIRECTORY: C:/เรียน/AI_Base/03_workflows
---
# Optional Tooling: Graphify (Codebase Knowledge Graph)

ใช้เป็นตัวช่วยหาบริบทและ dependency สำหรับโปรเจกต์ขนาดกลาง–ใหญ่ หรือช่วงที่ต้องไล่ผลกระทบข้ามหลายไฟล์ (ไม่ใช่ข้อบังคับสำหรับโปรเจกต์เล็ก)

## เมื่อไหร่ควรใช้
- เปิดโปรเจกต์ใหม่ที่โครงสร้างซับซ้อนหรือมีหลายชั้น (`client` / `server` / `shared` / `migrations`)
- ก่อนทำ Impact Analysis / Refactor / เชื่อมฟีเจอร์ข้ามโมดูล
- ต้องการดูภาพรวม subsystem และจุดเชื่อมต่อหลัก (god nodes) คู่กับ `docs/`

## กติกาใช้งานร่วมกับ AI_Base
1. **ใช้เป็น Context Aid เท่านั้น:** ห้ามใช้ผล query จากกราฟแทนการอ่านไฟล์จริงหรือตรวจ `git diff` ก่อนสรุปงาน
2. **คุม Scope ของ Output:** กำหนดใน `.gitignore` ของโปรเจกต์ให้ชัดว่าโฟลเดอร์ output (เช่น `graphify-out/`) จะเก็บไว้เฉพาะเครื่องหรืออัปเดตเฉพาะรอบที่จำเป็น
3. **ความปลอดภัยของ Repo:** หาก repo เป็น Public ให้ตรวจว่ากราฟหรือรายงานไม่ได้หลุดข้อมูลภายใน, secret หรือ path ที่ไม่ควรเปิดเผย
4. **ยืดหยุ่นตามเครื่องมือ:** เลือกติดตั้ง skill/platform เฉพาะเอเจนต์ที่ทีมใช้งานจริง และอัปเดตกราฟเฉพาะเมื่อโครงสร้างเปลี่ยนใหญ่ (ไม่ต้อง rebuild ทุกบรรทัดที่แก้)

## อัปเดตที่แนะนำในไฟล์อื่น
- `AGENTS.md`: เพิ่มบรรทัดเสริมว่า "หากมี graph/report ของโปรเจกต์ ให้ใช้ช่วยไล่ dependency ก่อนเปิดไฟล์จำนวนมาก แต่ยังต้องยืนยันกับโค้ดจริง"
- `04_checklists/checklists.md` (Kickoff): เพิ่มหัวข้อ Optional — ติดตั้ง/ตั้งค่าเครื่องมือช่วยค้นบริบท (ถ้าโปรเจกต์ต้องการ)


---

### SOURCE: 03_workflows/workflows.md
### DIRECTORY: C:/เรียน/AI_Base/03_workflows
---
# 03_workflows — เวิร์กโฟลว์การทำงานร่วมกับ AI

## 1. วิธีสั่ง AI (AI Prompting & Execution Rules)
- **ป้อนบริบทที่แม่นยำ (Context First):** ระบุไฟล์เป้าหมาย ชื่อฟังก์ชัน และกฎที่เกี่ยวข้องให้ชัด แทนการสั่งลอย ๆ เช่น `"ช่วยแก้ระบบประชุมให้หน่อย"`
- **แยกโหมด "คิด" กับ "ทำ" (Plan -> Execute):**
  - **ขั้นที่ 1 (Plan Mode):** สั่งให้วิเคราะห์ไฟล์ ระบุผลกระทบ และเสนอแผนสั้น ๆ ก่อน (ห้ามแก้ไฟล์ในขั้นนี้)
  - **ขั้นที่ 2 (Execute Mode):** เมื่ออนุมัติแผนแล้ว ค่อยสั่งให้ลงมือเขียนโค้ดทีละส่วน พร้อมระบุจุดที่ห้ามแตะ (Non-goals)
- **จำกัดขอบเขตให้เล็กและจบในรอบเดียว:** สั่งงานเป็นชิ้นเล็ก ๆ (1 ฟีเจอร์ย่อย หรือ 1 บั๊กต่อ 1 รอบสนทนา) เพื่อให้ตรวจ diff ง่ายและลดโอกาส AI หลอน (Hallucination)
- **แนบเกณฑ์ผ่านงาน (Definition of Done):** บอกเสมอว่าเสร็จแล้วต้องเทสต์อะไรบ้าง เช่น `"แก้เสร็จแล้วให้รัน typecheck, build และ test ให้ผ่าน"`

## 2. การทำ Vertical Slice (ผ่าฟีเจอร์แนวตั้ง)
ห้ามสร้างแยกชั้นตามแนวนอน (เช่น ทำ DB ครบทุกตาราง -> ทำ API ครบทุกเส้น -> ค่อยทำ UI ทีหลัง เพราะกว่าจะเห็นของจริงและรู้ว่าสเปกผิดก็สายไปแล้ว) ให้ผ่าฟีเจอร์เป็น **ชิ้นแนวตั้ง (Vertical Slice)** ที่ทำงานครบวงจรตั้งแต่หน้าบ้านยันหลังบ้านทีละ 1 Flow:
- **1 Slice = 1 Flow ที่ใช้งานได้จริง:** เช่น `"สร้างวาระการประชุม 1 รายการและบันทึกลง DB"` (มี UI ฟอร์มพื้นฐาน -> API 1 เส้น -> Validation -> DB 1 ตาราง -> แสดงผลลัพธ์)
- **ลำดับการไล่ทำใน 1 Slice:**
  1. **Contract & Schema:** นิยาม Type / Validation ใน `shared/` ก่อน
  2. **Backend & DB:** สร้างตาราง/migration + API เส้นนั้น + เทสต์ยิง API ให้ผ่าน
  3. **Frontend & States:** ต่อ UI กับ API (หรือคั่นด้วย adapter/mock เฉพาะช่วงที่ยังต่อจริงไม่ได้) พร้อมจัดการ Loading / Empty / Error ให้ครบ
  4. **Verify & Commit:** ตรวจใช้งานจริงตั้งแต่ต้นจนจบ แล้วค่อยเริ่ม Slice ถัดไป (เช่น แก้ไข / ลบ / การลงมติ)
- **ข้อดี:** ได้ของที่คลิกใช้งานได้จริงตั้งแต่วันแรก ลดงานค้าง และแก้สเปกได้เร็ว

## 3. การแก้บั๊กแบบไม่พังของเดิม (Safe Bug Fixing)
ใช้หลักการ **"พิสูจน์ -> จำกัดวง -> แก้ที่ต้นตอ -> ล็อกกันซ้ำ"**:
1. **จำลองบั๊กให้เกิดซ้ำก่อน (Reproduce First):** ห้ามเดาแล้วแก้ทันที ต้องระบุขั้นตอนที่ทำให้พังให้ได้ก่อน (ถ้าเขียน Test ที่รันแล้วแดง/Fail ตรงจุดบั๊กได้ยิ่งดี)
2. **หาต้นตอ (Root Cause) ไม่ใช่แปะพลาสเตอร์:** ไล่ดู Data Flow, Auth/Role guard และ Cache/State ว่าค่าเพี้ยนที่จุดไหน ห้ามใส่ `if (data) return` ดักปลายทางแบบมั่ว ๆ เพื่อกลบอาการ
3. **แก้ให้เล็กที่สุด (Minimal Diff):** แตะเฉพาะบรรทัดและไฟล์ที่เกี่ยวกับบั๊กนั้น ห้ามถือโอกาสจัดหน้าโค้ดหรือรีแฟกเตอร์ไฟล์อื่นปนเข้ามาใน Commit เดียวกัน
4. **ป้องกันการกลับมาพังซ้ำ (Regression Guard):**
   - เปลี่ยน Test ที่ Fail ในข้อ 1 ให้รันผ่าน (Green)
   - รัน Test Suite, Linter, Build และ Typecheck ทั้งโปรเจกต์เพื่อยืนยันว่าไม่กระทบฟีเจอร์ข้างเคียง


---

### SOURCE: 04_checklists/checklists.md
### DIRECTORY: C:/เรียน/AI_Base/04_checklists
---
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


---

### SOURCE: 05_stacks/php-mysql.md
### DIRECTORY: C:/เรียน/AI_Base/05_stacks
---
# Preset 2: PHP + MySQL (Traditional Web / Laravel / Vanilla PHP)

เน้นเรื่อง SQL Injection Prevention, Character Encoding และการแยก Logic ออกจาก View

## 1. Code Standard & Boundaries
- **บังคับ Strict Types & PSR:** ใส่ `declare(strict_types=1);` บนหัวไฟล์ PHP ทุกไฟล์ และยึดรูปแบบโค้ดตาม PSR-12
- **แยกชั้น Logic ออกจาก View:** ห้ามเขียนคำสั่ง SQL ปนในไฟล์ HTML/Template (`.php` view) ให้แยกไว้ใน Repository / Service / Model

## 2. Database & Encoding
- **ห้ามต่อ String เป็น SQL เด็ดขาด:** ใช้ PDO Prepared Statements (`?` หรือ `:named_param`) หรือ Query Builder / Eloquent ORM เท่านั้น (ตั้งค่า `ATTR_ERRMODE => ERRMODE_EXCEPTION` และ `ATTR_EMULATE_PREPARES => false`)
- **บังคับ `utf8mb4` ทั้งระบบ:** ตั้งค่า Database, Table และ PDO Connection เป็น `utf8mb4_unicode_ci` เพื่อรองรับภาษาไทยและ Emoji
- **Transaction & Engine:** ใช้ `InnoDB` เสมอเพื่อรองรับ Foreign Key และหุ้มงานที่แก้หลายตารางด้วย `$pdo->beginTransaction()` + `try/catch/rollBack()`

## 3. Web Security Baseline
- **XSS:** Escape ทุกค่าก่อนแสดงผลบน HTML (`htmlspecialchars($str, ENT_QUOTES, 'UTF-8')` หรือ `{{ }}` ใน Blade)
- **CSRF:** แนบและตรวจ CSRF Token ในทุก Form/Request ที่เปลี่ยนข้อมูล (`POST`, `PUT`, `DELETE`)
- **Session:** เปิดใช้ `HttpOnly`, `Secure` และ `SameSite=Lax` สำหรับ Session Cookie


---

### SOURCE: 05_stacks/react-hono-cloudflare.md
### DIRECTORY: C:/เรียน/AI_Base/05_stacks
---
# Preset 1: React + Hono + Cloudflare (Edge / Full-stack TypeScript)

เน้นเรื่อง End-to-End Type Safety, Edge Runtime Constraints และ Cloudflare Bindings

## 1. End-to-End Type Safety & Validation
- แชร์ Type ผ่าน Hono RPC: Export `AppType` จากฝั่ง Hono API ให้ฝั่ง React ใช้ผ่าน `hc<AppType>()` ห้ามเขียน `fetch()` พร้อมพิมพ์ URL และ Type ซ้ำเองฝั่งหน้าบ้าน
- `shared/` (หรือ `packages/schemas/`) เป็น Single Source of Truth สำหรับ Zod schemas, types, enums และ constants
- Validate ที่ขอบประตูด้วย `@hono/zod-validator` คู่กับ Schema จาก `shared/` ในทุก Route ที่มี Input และแยก business logic / DB query ไปไว้ใน `*.service.ts`

## 2. Edge Runtime & Cloudflare Bindings
- ห้ามใช้ Node.js built-in APIs ที่ไม่รองรับบน Workers (เช่น `fs`, `path` บางตัว) ให้ใช้ Web Standard APIs (`crypto.randomUUID()`, `fetch`, `Request`/`Response`)
- อ่าน Env/DB/KV/R2 ผ่าน `c.env` เท่านั้น ห้ามใช้ `process.env` และสร้าง Type Bindings คุมไว้เสมอ
- ตรวจ auth/role และ resource/product access ฝั่ง Server เสมอ ห้ามเชื่อ role หรือ header จำลองสิทธิ์จากฝั่ง Client
- ไฟล์ที่อัปเดตซ้ำได้ให้มี version query/key และตั้ง Cache header (เช่น `private, no-store` สำหรับไฟล์จำกัดสิทธิ์) ให้ตรงระดับความลับ

## 3. Database (D1 / Drizzle ORM)
- Schema แยกตาม domain และ re-export ที่ `index.ts`; สร้าง Migration ด้วย `drizzle-kit` และตรวจ SQL ก่อน apply เสมอ
- ระวังขีดจำกัดของ SQLite/D1 (เช่น จำนวน Bound Parameters ต่อ 1 Query, รองรับเฉพาะ `batch()` แทน `BEGIN TRANSACTION` แบบปกติ)

## 4. React, State & Routing
- ใช้ **TanStack Query** (`useQuery`, `useMutation`, invalidate) สำหรับ Server State; ห้ามยิง API ใน `useEffect` เปล่า ๆ
- Tailwind v4: เพิ่ม token ใน `@theme inline` (ไม่พึ่ง `tailwind.config.js` เก่า)
- SPA fallback ให้ router/assets config จัดการ อย่าเขียน catch-all คืน `index.html` ทับ `/api/*` และ `/health`
- ตรวจ `typecheck` และ `build` ให้ผ่านก่อนปล่อยตามกฎการ Deploy ของโปรเจกต์


---

### SOURCE: 06_project_init/docs-6-pack.template.md
### DIRECTORY: C:/เรียน/AI_Base/06_project_init
---
# 6-Doc Business Discovery Template (Blank / Reusable)

ใช้คัดลอกไปสร้างชุดเอกสารใน `docs/` ของแต่ละโปรเจกต์ โดยห้ามฝังโจทย์ธุรกิจตายตัวลงในไฟล์แม่แบบ

## กติกาการกรอกและอัปเดต
- ยึดเฉพาะข้อมูลที่ได้รับจากโจทย์ของโปรเจกต์นั้น หากยังไม่ชัดให้เขียนเป็นสมมติฐานพร้อมป้าย `[ต้องถามเจ้าของ]`
- เมื่อโจทย์เปลี่ยน ให้บันทึกใน `docs/CHANGE_LOG.md` ก่อน แล้วค่อยแก้เฉพาะไฟล์ที่ได้รับผลกระทบ

1. `docs/01-prd.md` — ภาพรวม, กลุ่มผู้ใช้, ฟีเจอร์ทีละขั้น, Out of Scope, รายการ `[ต้องถามเจ้าของ]`
2. `docs/02-trd.md` — เครื่องมือ/สแต็กที่เลือก, เหตุผล, ข้อจำกัด/ความปลอดภัย, ทางเลือกที่ไม่ได้เลือก
3. `docs/03-app-flow.md` — จุดเข้าใช้งาน, ลำดับหน้าจอ/การกด, เงื่อนไขพลาด/ปฏิเสธ, จุดจบของ Flow
4. `docs/04-design-brief.md` — โทนสี/อารมณ์, ฟอนต์, องค์ประกอบแต่ละหน้า, โหมดการแสดงผลและ Responsive
5. `docs/05-backend-schema.md` — รายการข้อมูลที่เก็บ, ความสัมพันธ์คร่าว ๆ, ตารางสิทธิ์ตามบทบาท
6. `docs/06-implementation-plan.md` — ลำดับเฟสการสร้าง, เกณฑ์ตรวจรับแต่ละเฟส
7. `docs/CHANGE_LOG.md` — ประวัติการเปลี่ยนโจทย์ (วันที่ / หัวข้อ / ไฟล์ที่กระทบ / สถานะ)


---

### SOURCE: 06_project_init/project-spec.template.md
### DIRECTORY: C:/เรียน/AI_Base/06_project_init
---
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


---

### SOURCE: AGENTS.md
### DIRECTORY: C:/เรียน/AI_Base
---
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


---

### SOURCE: README.md
### DIRECTORY: C:/เรียน/AI_Base
---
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


---
