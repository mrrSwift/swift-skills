---
name: swift-api
description: ساخت و توسعه API و ماژول‌های بک‌اند در Monorepo با استفاده از Bun، Hono، Zod و MongoDB یا PostgreSQL مطابق ساختار Resource-Oriented پروژه (پوشه‌های R.*).
---

# Skill: Bun + Hono + Zod + (Mongo/Postgres) API Architect

## 1. هدف (Purpose)
این اسکیل برای ساخت، توسعه و ریفکتور سرویس‌های بک‌اند در `apps/api` و هماهنگ‌سازی آن با کل Monorepo (`apps/web`, `apps/app`) استفاده می‌شود. تمام کدهای تولیدی باید دقیقاً از معماری ماژولار مبتنی بر منبع (`R.<Resource>`) و لایه‌بندی پروژه پیروی کنند.

## 2. قوانین کلی ساختار پوشه‌ها (Directory Conventions)

### ریشه Monorepo
- `apps/api`: سرویس بک‌اند (Bun + Hono)
- `apps/web`: فرانت‌اند وب
- `apps/app`: اپلیکیشن (موبایل/دسکتاپ)
- `docs/`, `infra/`, `Scripts/`

### درون `apps/api/src`
- `common/`:
  - `functions/`: توابع کمکی خالص (Pure utilities)
  - `guards/`: گاردهای احراز هویت و سطح دسترسی
  - `jobs/`: تسک‌های پس‌زمینه (Cron/Queue)
  - `middlewares/`: میدلورهای عمومی Hono
- `config/`:
  - `db.ts`: راه‌اندازی دیتابیس (MongoDB یا PostgreSQL)
  - `s3.ts`, `email.ts`, `sms.ts`, `socket.ts`: کانفیگ سرویس‌های خارجی
- `R.<ResourceName>/`: هر دامنه/موجودیت با پیشوند `R.` (مثلاً `R.lobby`, `R.user`, `R.payment`)

### ساختار استاندارد داخل هر ماژول `R.<resource>`
هر ماژول باید فایل‌های زیر را با نام‌گذاری `camelCase` و پیشوند نام ماژول داشته باشد:
- `<resource>.routes.ts`: تعریف Router هونو و اتصال Validator/Guard به Controller
- `<resource>.controller.ts`: دریافت Context، خواندن ورودی‌های اعتبارسنجی‌شده و برگرداندن پاسخ استاندارد
- `<resource>.service.ts`: منطق کسب‌وکار، هماهنگی بین Storeها و سرویس‌های خارجی
- `<resource>.validator.ts`: اسکیمای Zod برای Body، Query، Params و Header
- `<resource>.schema.ts`: مدل دیتابیس (Postgres/SQL یا Mongo/Mongoose)
- `<resource>.types.ts`: اینترفیس‌ها و تایپ‌های اختصاصی ماژول
- `<resource>.store.ts` (در صورت نیاز): لایه دسترسی به داده، کش یا وضعیت شبکه
- `<resource>.gateway.ts` (در صورت نیاز): WebSocket / SSE / Real-time
- `<resource>.<Integration>.ts` (در صورت نیاز): مثل `lobby.livekit.ts`
- اسکیماهای کمکی: `<resource>Log.schema.ts`, `<resource>Message.schema.ts`, `<resource>Report.schema.ts`

## 3. استک فنی و قوانین کدنویسی

### Runtime & Framework
- اجرای کد و تست با **Bun** (`bun run`, `bun test`).
- وب فریمورک: **Hono**.
- اعتبارسنجی: **Zod** (همیشه در فایل `*.validator.ts` تعریف شود؛ استفاده از `@hono/zod-validator` یا میدلور اختصاصی در `common/middlewares`).
- زبان: TypeScript Strict Mode.

### دیتابیس (PostgreSQL یا MongoDB)
- انتخاب دیتابیس باید از طریق `config/db.ts` و متغیرهای محیطی `.env` مدیریت شود.
- **برای PostgreSQL:** استفاده از Drizzle ORM یا Prisma در فایل‌های `*.schema.ts`.
- **برای MongoDB:** استفاده از Mongoose یا درایور رسمی Bun Mongo در فایل‌های `*.schema.ts`.
- هر ماژول باید اسکیمای اصلی و اسکیماهای جانبی (Log/Message/Report) را در همان پوشه `R.*` نگهداری کند.
- از `*.store.ts` برای عملیات پیچیده دیتابیس، تراکنش‌ها یا کش (مثل Redis/In-Memory Network Store) استفاده شود.

## 4. الگوی کدنویسی (Code Templates)


### الف) Validator (`<resource>.validator.ts`)
```ts
import { z } from "zod";

export const createLobbySchema = z.object({
  title: z.string().min(3).max(100),
  isPrivate: z.boolean().default(false),
});

export const lobbyParamsSchema = z.object({
  id: z.string().uuid(), // یا z.string().regex(/^[0-9a-fA-F]{24}$/) برای Mongo
});

export type CreateLobbyInput = z.infer<typeof createLobbySchema>;
```

### ب) Schema (`<resource>.schema.ts`)
```ts
// نمونه PostgreSQL (Drizzle) یا MongoDB (Mongoose)
// نام‌گذاری بر اساس نام ماژول: lobby.schema.ts, lobbyLog.schema.ts
```

### ج) Service (`<resource>.service.ts`)
```ts
import type { CreateLobbyInput } from "./lobby.types";

export class LobbyService {
  static async create(input: CreateLobbyInput, userId: string) {
    // Business logic
  }
}
```

### د) Controller (`<resource>.controller.ts`)
```ts
import type { Context } from "hono";
import { LobbyService } from "./lobby.service";

export const lobbyController = {
  create: async (c: Context) => {
    const body = c.req.valid("json" as never) as any;
    const user = c.get("user");
    const result = await LobbyService.create(body, user.id);
    return c.json({ success: true, data: result }, 201);
  },
};
```

### هـ) Routes (`<resource>.routes.ts`)
```ts
import { Hono } from "hono";
import { zValidator } from "@hono/zod-validator";
import { createLobbySchema } from "./lobby.validator";
import { lobbyController } from "./lobby.controller";

export const lobbyRoutes = new Hono();

lobbyRoutes.post("/", zValidator("json", createLobbySchema), lobbyController.create);
```

## 5. گردش کار تولید کد (Execution Workflow)

هنگام دریافت پرامپت کاربر برای ساخت یک فیچر یا ماژول جدید:
1. **بررسی مستندات و وضعیت:** فایل‌های `AGENTS.md`، `DESIGN.md` و `apps/api/todo.md` را بررسی کن.
2. **تشخیص یا ساخت ماژول:** اگر ماژول `R.<name>` وجود ندارد، آن را در `apps/api/src/R.<name>` بساز.
3. **تعریف تایپ و ولیدیتور:** ابتدا `<name>.types.ts` و `<name>.validator.ts` را با Zod بنویس.
4. **طراحی دیتابیس:** `<name>.schema.ts` (و اسکیماهای Log/Message/Report در صورت نیاز) را برای دیتابیس هدف (Mongo یا Postgres) بساز.
5. **پیاده‌سازی لایه داده و منطق:** `<name>.store.ts` (در صورت نیاز) و `<name>.service.ts` را پیاده کن.
6. **کنترلر و روت:** `<name>.controller.ts` و `<name>.routes.ts` را بساز.
7. **اتصال به `index.ts`:** روت‌های ماژول را در `apps/api/src/index.ts` ثبت کن.
8. **Real-time / Third-party:** در صورت نیاز `gateway.ts` یا فایل‌های یکپارچه‌سازی مثل `livekit.ts` را اضافه کن.
9. **تست و مستندسازی:** تست‌ها را در `apps/api/test` اضافه کن و `todo.md` را به‌روزرسانی کن.

## 6. قوانین پاسخ‌دهی به پرامپت
- همیشه کدهای کامل و قابل اجرا با Bun تولید کن.
- از `any` غیرضروری پرهیز کن و تایپ‌ها را از Zod (`z.infer`) استخراج کن.
- ساختار پاسخ‌های API را یکدست نگه دار (مثلاً `{ success: boolean, data?: T, error?: string }`).
- در صورت انتخاب بین MongoDB و PostgreSQL، از کاربر بپرس یا بر اساس `config/db.ts` فعلی پروژه تصمیم بگیر.
```

---

## ۳. نحوه استفاده از این Skill در پرامپت

وقتی می‌خواهید یک قابلیت جدید بسازید، به Agent خود (Cursor/Claude/Windsurf) این‌گونه پرامپت بدهید:

> **پرامپت نمونه:**
> «طبق اسکیل `swift-api`، ماژول `R.reservation` را برای رزرو سالن با PostgreSQL (یا MongoDB) بساز. نیاز دارم به اسکیمای اصلی، اسکیمای `reservationLog`، ولیدیتورهای Zod برای ساخت و لغو رزرو، سرویس، کنترلر، روت‌ها و ثبت آن در `src/index.ts`.»

اگر مایل هستید، می‌توانید بگویید دیتابیس اصلی پروژه‌تان در `config/db.ts` دقیقاً **MongoDB** است یا **PostgreSQL** تا قالب `*.schema.ts` و `*.store.ts` را برای همان ORM/ODM (مثلاً Mongoose یا Drizzle/Prisma) به صورت اختصاصی‌تر در Skill جایگزین کنم.