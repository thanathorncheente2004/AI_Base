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
