# منصة مدرسة الشهيد أحمد مختار صالح الإعدادية

منصة تعليمية مدرسية: حسابات وحدة صدارة مشتركة لكل الطلاب، دردشة مدرسية واحدة يراها الجميع، واختبارات في 5 مواد لكل صف من بنك أسئلة يضم 225 سؤالًا (15 سؤال لكل مادة/صف).

## أول تشغيل (مهم)

1. تأكد إن قاعدة بيانات Postgres متوفرة (متغيّر البيئة `DATABASE_URL`) — Replit يوفرها تلقائيًا.
2. شغّل: `pnpm --filter @workspace/db run push` لإنشاء الجداول (`students`, `chat_messages`, `quiz_attempts`).
3. شغّل السيرفر: `pnpm --filter @workspace/api-server run dev` (بورت 5000/8080 حسب البيئة).
4. شغّل الواجهة: `pnpm --filter @workspace/school-learning-platform run dev`.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

_Populate as you build — short repo map plus pointers to the source-of-truth file for DB schema, API contracts, theme files, etc._

## Architecture decisions

- كل البيانات المشتركة (الحسابات، النقاط، الدردشة، نتائج الاختبارات) تعيش في Postgres عبر `@workspace/db`، وليس في `localStorage` — عشان كل الطلاب يشوفوا نفس البيانات بغض النظر عن الجهاز.
- `localStorage` على جهاز الطالب يُستخدم فقط لتذكّر اسم المستخدم بعد تسجيل الدخول (الجلسة)، وشعار المدرسة الاختياري على الشاشة الجانبية — مفيش بيانات مشتركة بتتخزن محليًا.
- كلمات المرور مشفّرة بـ `scrypt` (مكتبة `node:crypto` المدمجة) — لا يوجد رمز جلسة (token) حقيقي، تسجيل الدخول بسيط بالاسم وكلمة المرور فقط، وده مناسب لمنصة مدرسية داخلية بدون بيانات حساسة.
- بنك الأسئلة (`artifacts/api-server/src/data/questions.ts`) ثابت في كود السيرفر وليس في قاعدة البيانات — 225 سؤال (5 مواد × 3 صفوف × 15 سؤال)، ويمكن تعديله أو إضافة أسئلة له مباشرة كملف TypeScript.
- الطالب ياخد نقاط اختبار واحدة فقط لكل (صف + مادة) — إعادة المحاولة للمراجعة لا تضيف نقاط مرة تانية (جدول `quiz_attempts`).

## Product

منصة طلابية بحساب واحد لكل طالب (اسم مستخدم + كلمة مرور + الصف الدراسي)، تشمل:
- **الرئيسية**: تقدم الطالب، ولوحة صدارة مشتركة تعرض كل الطلاب مرتبين بالنقاط.
- **اختبر نفسك**: اختيار مادة من 5 مواد (عربي، إنجليزي، رياضيات، علوم، دراسات اجتماعية) حسب صف الطالب، وحل أسئلة اختيار من متعدد لكسب نقاط.
- **غرفة المدرسة**: دردشة نصية واحدة يشترك فيها كل الطلاب من كل الصفوف (تحديث كل 3 ثوانٍ)، مع إمكانية تعديل/حذف رسالة الطالب نفسه.
- **الملف الشخصي**: تعديل الاسم والصف والصورة الشخصية.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

_Populate as you build — sharp edges, "always run X before Y" rules._

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
