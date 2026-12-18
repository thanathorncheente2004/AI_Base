# Preset 1: React + Hono + Cloudflare (Edge / Full-stack TypeScript)

เน้นเรื่อง End-to-End Type Safety, Edge Runtime Constraints และ Cloudflare Bindings

## 1. End-to-End Type Safety & Validation
- **แชร์ Type ผ่าน Hono RPC:** Export `AppType` จากฝั่ง Hono API ไปให้ฝั่ง React ใช้ผ่าน `hc<AppType>()` ห้ามเขียน `fetch()` พร้อมพิมพ์ URL และ Type ซ้ำเองฝั่งหน้าบ้าน
- **Validate ที่ขอบประตูด้วย Zod:** ใช้ `@hono/zod-validator` คู่กับ Schema จาก `packages/schemas/` (หรือ `src/shared/`) ในทุก Route ที่มี Input

## 2. Edge Runtime & Cloudflare Bindings
- **คุมกฎ Edge Runtime:** ห้ามใช้ Node.js built-in APIs ที่ไม่รองรับบน Workers (เช่น `fs`, `path` บางตัว) ให้ใช้ Web Standard APIs (`crypto.randomUUID()`, `fetch`, `Request`/`Response`)
- **จัดการ Bindings อย่างปลอดภัย:** อ่านค่า Env/DB/KV/R2 ผ่าน `c.env` เท่านั้น ห้ามใช้ `process.env` และสร้าง Type Bindings คุมไว้เสมอ
- **Auth & Role Guard:** ตรวจสิทธิ์ฝั่ง Worker/Server ทุกครั้ง ห้ามเชื่อ role หรือ header จำลองสิทธิ์จากฝั่ง Client เป็นแหล่งความจริง
- **R2 & File Freshness:** ไฟล์ที่อัปเดตซ้ำได้ให้มี version query/key และตั้ง Cache header (เช่น `private, no-store` สำหรับไฟล์จำกัดสิทธิ์) ให้ตรงระดับความลับ

## 3. Database (D1 / Drizzle ORM)
- รันผ่าน Drizzle ORM และสร้าง Migration ด้วย `drizzle-kit` เสมอ
- ระวังขีดจำกัดของ SQLite/D1 (เช่น จำนวน Bound Parameters ต่อ 1 Query, รองรับเฉพาะ `batch()` แทน `BEGIN TRANSACTION` แบบปกติ)

## 4. React & State Management
- ใช้ **TanStack Query** จัดการ Server State และ Caching ห้ามยิง API ใน `useEffect` เปล่า ๆ
- ยึด `npm run build` / `typecheck` และ `npx wrangler deploy` (หรือตามสคริปต์ของโปรเจกต์) เป็นเกณฑ์ตรวจก่อนปล่อย
