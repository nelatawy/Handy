<div align="center">

# Handy | هاندي

**فني موثوق، في متناول يدك · A trust-first marketplace for home services**

منصة خدمات منزلية لحظية تربط المستخدمين بالفنيين القريبين — مبنية باستخدام Angular 21 و Flask و Socket.IO و PostgreSQL.

<p>
  <img src="https://img.shields.io/badge/Angular-21-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 21" />
  <img src="https://img.shields.io/badge/Python-Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/i18n-AR%20%7C%20EN-0284C7?style=flat-square" alt="Arabic and English" />
</p>

<p>
  <a href="#العربية">العربية</a> ·
  <a href="#english">English</a>
</p>

<p>
  <a href="#الفيديو-التوضيحي">الفيديو</a> ·
  <a href="#لقطات-الشاشة">لقطات الشاشة</a> ·
  <a href="#المعمارية-والتقنيات-المستخدمة">التقنيات</a> ·
  <a href="#إزاي-بتشتغل">إزاي بتشتغل</a> ·
  <a href="#التشغيل-السريع">التشغيل السريع</a> ·
  <a href="#التحقق-والاختبارات">الاختبارات</a> ·
  <a href="#المستندات">المستندات</a>
</p>

</div>

---

## العربية

*For the English version, scroll down to [English](#english).*

هاندي منصة تربط الناس المحتاجة لخدمة منزلية بالفنيين المناسبين القريبين منها — بنفس فكرة تطبيقات توصيل الركاب، بس للسباكة والكهرباء والنجارة وغيرهم من الحرف. المستخدم ينشر طلبه، يستقبل عروض أسعار لحظية، يختار الفني المناسب، يتابع مهمته، ويدفع فقط بعد ما الشغل يخلص فعلاً. التطبيق يدعم العربية (RTL) والإنجليزية.

### الفيديو التوضيحي

[مشاهدة الفيديو التوضيحي](https://drive.google.com/file/d/1LbaJne4zyKY5bRBFEMpfDtU9MIU_-O2e/view?usp=sharing)

### لقطات الشاشة

![Screenshot 1](docs/screenshots/screenshot-1.png)
![Screenshot 2](docs/screenshots/screenshot-2.png)
![Screenshot 3](docs/screenshots/screenshot-3.png)
![Screenshot 4](docs/screenshots/screenshot-4.png)
![Screenshot 5](docs/screenshots/screenshot-5.png)
![Screenshot 6](docs/screenshots/screenshot-6.png)
![Screenshot 7](docs/screenshots/screenshot-7.png)

### المعمارية والتقنيات المستخدمة

| الطبقة | التقنية |
| :--- | :--- |
| الواجهة الأمامية | Angular 21 (مكونات standalone وإدارة حالة بالـ signals)، SCSS، `@ngx-translate` (عربي/إنجليزي مع دعم RTL)، `socket.io-client` |
| الواجهة الخلفية | Python + Flask (blueprints)، `flask-socketio`، Marshmallow، SQLAlchemy + Alembic |
| قاعدة البيانات | PostgreSQL (مستضافة على Supabase) |
| التوثيق | `flask-jwt-extended` وتشفير bcrypt لكلمات المرور |
| الاتصال اللحظي | Socket.IO (`eventlet` في الإنتاج، `threading` في `pytest`) |
| الدفع | Paymob (صفحة دفع مستضافة، بطاقات ومحافظ إلكترونية)؛ 5٪ رسوم منصة تضاف فوق سعر الفني |
| التحقق من الهاتف | AuthEvo — رمز تحقق عبر واتساب مع تيليغرام كبديل تلقائي |
| المساعدة الذكية | Gemini Flash — لتحسين وصف الطلب واقتراح نوع الفني المناسب |
| تخزين الصور | Supabase Storage (رفع مباشر من المتصفح، بحد أقصى 5 صور لكل طلب) |

<details>
<summary>هيكل المشروع</summary>

```text
Handy/
├── backend/       Flask REST & Socket.IO API، ترحيلات Alembic، سكربت بيانات تجريبية، اختبارات pytest
├── frontend/      تطبيق Angular 21 (مسارات المستخدم والفني، عربي/إنجليزي، متغيرات SCSS)
├── docs/          المواصفات، خطط المعمارية، تعاقد الـ API، قائمة النشر، البرومبتات، ولقطات الشاشة
├── .agents/       مهارات التصميم للمشروع
├── .claude/       روابط رمزية إلى .agents/skills/
├── SKILLS.md      فهرس المهارات
└── skills-lock.json
```

</details>

### إزاي بتشتغل

| الدور | المسار |
| :--- | :--- |
| **المستخدم** | ينشر طلب (مع اقتراح ذكي وصور اختيارية) ← يستقبل عروض لحظية ← يختار فني ← يتابع المهمة (`قيد الانتظار ← جارٍ التنفيذ ← مكتمل`) ← يدفع عند الانتهاء (Paymob أو نقدًا) ← يقيّم الفني (1–5 نجوم) |
| **الفني** | يشوف الطلبات حسب تخصصه ← يقبل أو يرفض ← يسعّر شغله (5٪ رسوم منصة تضاف على السعر الظاهر للمستخدم؛ الفني يقبض سعره كامل) ← يتم إخطاره عند الاختيار ← يضاف المبلغ لرصيده عند الاكتمال ← يسحب عبر Paymob |

#### مراحل المهمة

```text
Pending ──▶ Started ──▶ Finished ──▶ (تحصيل الدفع + طلب التقييم)
   │            │
   └────────────┴──▶ Canceled (بواسطة المستخدم أو الفني — بدون تحصيل أي مبلغ)
```

الدفع بيتحصّل **فقط** عند حالة `Finished` — فالإلغاء لا يحتاج أي استرجاع أموال.

### التشغيل السريع

#### 1. الواجهة الخلفية (Backend)

```bash
cp backend/.env.example backend/.env
# املأ DATABASE_URL و SECRET_KEY و JWT_SECRET_KEY ومفاتيح المزوّدين
# (AUTHEVO_MODE و PAYMOB_MODE مضبوطين على mock للتطوير المحلي)

cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
flask --app run.py db upgrade
python -m scripts.seed          # بيانات تجريبية اختيارية
python run.py                   # http://localhost:5000 (REST + Socket.IO)
```

#### 2. الواجهة الأمامية (Frontend)

```bash
cd frontend
npm ci
npm start                       # http://localhost:4200 ويتصل بـ http://localhost:5000
```

> **ملاحظة:** ملف `frontend/src/environments/environment.ts` يتصل بـ `http://localhost:5000`، وملف `backend/.env.example` يضبط `FRONTEND_URL=http://localhost:4200` حتى يسمح CORS و Socket.IO لخادم التطوير المحلي.

### التحقق والاختبارات

```bash
# اختبارات الـ backend (pytest)
cd backend && pytest

# اختبارات الـ frontend (Vitest)
cd frontend && npm test

# بناء نسخة الإنتاج للـ frontend
cd frontend && npm run build
```

### المستندات

| المستند | المحتوى |
| :--- | :--- |
| [APP_DESCRIPTION.md](docs/APP_DESCRIPTION.md) | المواصفة الكاملة للمنتج: الأدوار، المسارات، الدفع، التقييم، والتحقق من الهاتف |
| [FRONTEND_PLAN.md](docs/FRONTEND_PLAN.md) | معمارية Angular، هيكل الملفات، وتعاقد الـ API |
| [BACKEND_PLAN.md](docs/BACKEND_PLAN.md) | معمارية Flask، نموذج البيانات، وتعاقد الـ API الموحّد |
| [api-contract.md](docs/api-contract.md) | تعاقد REST و Socket.IO المنفّذ والقيود المعروفة |
| [MERGE_PLAN.md](docs/MERGE_PLAN.md) | سجل التوفيق بين الواجهة الأمامية والخلفية |
| [DEPLOYMENT.md](docs/DEPLOYMENT.md) | قائمة التحقق للنشر على الإنتاج |
| [prompts/](docs/prompts/) | البرومبتات الأصلية (`BACKEND_PROMPT.md`, `FRONTEND_PROMPT.md`) |

---

## English

*للنسخة العربية، ارجع إلى [العربية](#العربية).*

Users post a repair or installation request with optional photos and a trade (`plumber`, `electrician`, `carpenter`, `it`). Nearby matching handymen receive it in real time over Socket.IO, quote a price, and compete live. Once the user picks an offer, they drive the job lifecycle (`Pending → Started → Finished`) and pay only after the work is confirmed done. Both Arabic (RTL) and English are supported in-app.

### Demo

[Watch demo video](https://drive.google.com/file/d/1LbaJne4zyKY5bRBFEMpfDtU9MIU_-O2e/view?usp=sharing)

### Screenshots

![Screenshot 1](docs/screenshots/screenshot-1.png)
![Screenshot 2](docs/screenshots/screenshot-2.png)
![Screenshot 3](docs/screenshots/screenshot-3.png)
![Screenshot 4](docs/screenshots/screenshot-4.png)
![Screenshot 5](docs/screenshots/screenshot-5.png)
![Screenshot 6](docs/screenshots/screenshot-6.png)
![Screenshot 7](docs/screenshots/screenshot-7.png)

### Architecture and stack

The Angular 21 client communicates with a Flask backend over REST (JWT auth) and Socket.IO. Requests, offers, selections, job-status changes, cancellations, and payment confirmations are pushed in real time to user, request, and trade-scoped rooms.

| Layer | Technology |
| :--- | :--- |
| Frontend | Angular 21 (standalone components, signals), SCSS, `@ngx-translate` (AR/EN, RTL), `socket.io-client` |
| Backend | Python + Flask (blueprints), `flask-socketio`, Marshmallow, SQLAlchemy + Alembic |
| Database | PostgreSQL (Supabase-hosted) |
| Auth | `flask-jwt-extended`, bcrypt |
| Realtime | Socket.IO (`eventlet` in production, `threading` in `pytest`) |
| Payments | Paymob (hosted checkout, cards & mobile wallets); 5% platform fee added on top of worker quote |
| Phone verification | AuthEvo (WhatsApp OTP with Telegram fallback) |
| AI assistance | Gemini Flash (polishes request description and suggests worker type) |
| Image storage | Supabase Storage (client-side upload, max 5 images per request) |

<details>
<summary>Repository layout</summary>

```text
Handy/
├── backend/       Flask REST & Socket.IO API, Alembic migrations, seed script, pytest suite
├── frontend/      Angular 21 web app (user & worker flows, AR/EN i18n, SCSS design tokens)
├── docs/          Specs, architecture plans, API contract, deployment checklist, prompts, screenshots
├── .agents/       Project design skills
├── .claude/       Symlinks to .agents/skills/
├── SKILLS.md      Skill index
└── skills-lock.json
```

</details>

### How it works

| Role | Flow |
| :--- | :--- |
| **User** | Post a request (optional AI suggestion + photos) → receive live offers → choose a handyman → track job (`Pending → Started → Finished`) → pay on completion (Paymob or cash) → rate 1–5 stars |
| **Handyman** | Filter requests by fixed trade → accept or decline → quote a price (5% fee added for user; worker receives full quote) → get notified on selection → receive balance credit on completion → withdraw via Paymob |

#### Job lifecycle

```text
Pending ──▶ Started ──▶ Finished ──▶ (payment charged, rating prompt)
   │            │
   └────────────┴──▶ Canceled (by user or handyman — no payment ever taken)
```

Payment is charged **only** at `Finished`, so cancellations never require refunds.

### Quick start

#### 1. Backend server

```bash
cp backend/.env.example backend/.env
# Fill in DATABASE_URL, SECRET_KEY, JWT_SECRET_KEY, and provider keys
# (AUTHEVO_MODE and PAYMOB_MODE default to mock for local dev)

cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
flask --app run.py db upgrade
python -m scripts.seed          # Optional sample data
python run.py                   # http://localhost:5000 (REST + Socket.IO)
```

#### 2. Frontend web app

```bash
cd frontend
npm ci
npm start                       # http://localhost:4200, targets http://localhost:5000
```

> **Note:** `frontend/src/environments/environment.ts` points to `http://localhost:5000`. `backend/.env.example` sets `FRONTEND_URL=http://localhost:4200` so CORS and Socket.IO allow the local Angular dev server.

### API overview

Full request/response schemas and known limitations are documented in [docs/api-contract.md](docs/api-contract.md).

| Group | Endpoints |
| :--- | :--- |
| Auth | `POST /api/auth/register`, `POST /api/auth/login` |
| OTP | `POST /api/otp/send`, `POST /api/otp/verify` |
| AI | `POST /api/ai-suggest` |
| Requests & offers | `POST /api/requests`, `GET /api/requests/mine`, `GET /api/requests/<id>`, `GET /api/requests/<id>/offers`, `POST /api/requests/<id>/offer`, `POST /api/requests/<id>/decline`, `POST /api/requests/<id>/choose`, `POST /api/requests/<id>/cancel` |
| Jobs & ratings | `GET /api/jobs/active`, `GET /api/jobs/<id>`, `PATCH /api/jobs/<id>/status`, `POST /api/jobs/<id>/cancel`, `POST /api/jobs/<id>/rate`, `POST /api/jobs/<id>/payout` |
| Payments & webhooks | `GET /api/payments/history`, `POST /api/webhooks/paymob` |
| Users | `GET /api/users/me`, `PUT /api/users/me` |
| Workers | `GET /api/workers/me/requests`, `GET /api/workers/me`, `PUT /api/workers/me`, `GET /api/workers/me/earnings`, `GET /api/workers/<id>`, `GET /api/workers/<id>/ratings` |

Socket.IO events emitted by the server: `new_request`, `request_closed`, `new_offer`, `offer_chosen`, `offer_rejected`, `job_status_changed`, `job_canceled_by_user`, `job_canceled_by_worker`, `payment_confirmed`, and `payment_failed`.

### Verification

```bash
# Backend tests (pytest)
cd backend && pytest

# Frontend unit tests (Vitest)
cd frontend && npm test

# Frontend production build
cd frontend && npm run build
```

### Documentation

| Document | Contents |
| :--- | :--- |
| [APP_DESCRIPTION.md](docs/APP_DESCRIPTION.md) | Full product spec: roles, flows, payments, ratings, OTP |
| [FRONTEND_PLAN.md](docs/FRONTEND_PLAN.md) | Angular architecture, folder structure, and API contract |
| [BACKEND_PLAN.md](docs/BACKEND_PLAN.md) | Flask architecture, data model, and reconciled API contract |
| [api-contract.md](docs/api-contract.md) | Implemented REST and Socket.IO contract and known limitations |
| [MERGE_PLAN.md](docs/MERGE_PLAN.md) | Frontend ↔ backend reconciliation log |
| [DEPLOYMENT.md](docs/DEPLOYMENT.md) | Production deployment checklist |
| [prompts/](docs/prompts/) | Original build prompts (`BACKEND_PROMPT.md`, `FRONTEND_PROMPT.md`) |
