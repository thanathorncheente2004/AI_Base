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
