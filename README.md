# 🇮🇷 سامانه مدیریت ایثارگران
## Ehsargaran App - Veterans Benefits Management System

سامانه جامع و حرفه‌ای برای مدیریت مزایا، معافیت‌ها و خدمات ایثارگران

---

## 🚀 ویژگی‌های اصلی

### 👤 مدیریت اطلاعات ایثارگران
- ثبت و مدیریت پروفایل ایثارگران
- ذخیره سابقه خدمات نظامی
- مدیریت میزان جانباختگی و جراحتی
- سیستم دسته‌بندی و تصنیف

### 📄 صدور مدارک و گواهی‌نامه
- تولید خودکار گواهی‌نامه‌ها
- مدیریت سند و فایل
- ارسال الکترونیکی مدارک
- آرشیو و تاریخچه مدارک

### 💰 محاسبه مزایا و معافیت‌ها
- محاسبه خودکار مزایا ماهانه
- سیستم معافیت مالیاتی
- سیستم بیمه و تأمین اجتماعی
- گزارش مزایا و برات

### 📋 سیستم درخواست و تقاضا
- ثبت درخواست‌های مختلف
- ردیابی وضعیت درخواست
- سیستم تاییدیه‌ها
- نوتیفیکیشن خودکار

### 📊 گزارشات و آمار
- گزارشات جامع و تفصیلی
- نمودار و آمار بصری
- Export به PDF و Excel
- تحلیل و آنالیتیکس

### 💳 سیستم پرداخت
- درگاه پرداخت آنلاین
- مدیریت تراکنش‌ها
- صورت‌حساب الکترونیکی
- گزارش مالی

### 🔐 سیستم احراز هویت و مجوز
- ورود امن با رمز
- احراز دو عاملی (2FA)
- نقش‌های کاربری (Admin, Manager, User)
- تاریخچه فعالیت

### 📱 رابط کاربری
- طراحی واکنش‌گرا (Responsive)
- رابط کاربری ساده و شهودی
- دارک مود
- پشتیبانی موبایل

---

## 🛠️ فناوری استفاده شده

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Authentication**: JWT + Bcrypt
- **Validation**: Joi / Zod
- **Documentation**: Swagger/OpenAPI

### Frontend
- **Framework**: React 18+
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit
- **HTTP Client**: Axios
- **UI Components**: Shadcn/ui
- **Charts**: Chart.js / Recharts
- **Form**: React Hook Form
- **Routing**: React Router v6

### Database
- **System**: PostgreSQL 14+
- **ORM**: Prisma
- **Migrations**: Prisma Migrate

### DevOps
- **Version Control**: Git
- **Containerization**: Docker
- **Deployment**: Docker Compose
- **CI/CD**: GitHub Actions
- **Environment**: .env configuration

---

## 📁 ساختار پروژه

```
ehsargaran-app/
├── backend/                 # سرور Node.js
│   ├── src/
│   │   ├── controllers/     # Controller‌های API
│   │   ├── routes/          # مسیر‌های API
│   │   ├── models/          # Database Models (Prisma)
│   │   ├── middleware/      # Middleware‌ها
│   │   ├── services/        # Business Logic
│   │   ├── utils/           # Utility Functions
│   │   ├── validators/      # Validation Schemas
│   │   └── index.ts         # Entry Point
│   ├── prisma/
│   │   ├── schema.prisma    # Database Schema
│   │   └── migrations/      # Database Migrations
│   ├── .env.example         # Environment Variables Template
│   ├── package.json
│   ├── tsconfig.json
│   └── Dockerfile
│
├── frontend/                # React Application
│   ├── src/
│   │   ├── components/      # React Components
│   │   ├── pages/           # صفحات اصلی
│   │   ├── store/           # Redux Store
│   │   ├── services/        # API Services
│   │   ├── hooks/           # Custom Hooks
│   │   ├── types/           # TypeScript Types
│   │   ├── utils/           # Utility Functions
│   │   ├── styles/          # Global Styles
│   │   ├── App.tsx
│   │   └── index.tsx
│   ├── public/              # Static Files
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── Dockerfile
│
├── docker-compose.yml       # Docker Compose Configuration
├── .gitignore
├── .github/
│   └── workflows/           # GitHub Actions CI/CD
├── docs/                    # Documentation
└── README.md
```

---

## 🚀 شروع سریع

### الزامات
- Node.js 18+
- PostgreSQL 14+
- Docker & Docker Compose (اختیاری)
- Git

### نصب و راه‌اندازی

#### 1. Clone Repository
```bash
git clone https://github.com/alibahramic29-bit/ehsargaran-app.git
cd ehsargaran-app
```

#### 2. Setup Backend
```bash
cd backend
cp .env.example .env
npm install
npm run prisma:migrate
npm run dev
```

#### 3. Setup Frontend
```bash
cd ../frontend
cp .env.example .env
npm install
npm run dev
```

#### 4. استفاده از Docker
```bash
docker-compose up -d
```

---

## 📚 API Documentation

API Documentation در دسترس خواهد بود در:
```
http://localhost:3000/api/docs
```

---

## 👥 نقش‌های کاربری

- **Admin**: دسترسی کامل به سامانه
- **Manager**: مدیریت ایثارگران و درخواست‌ها
- **User**: ایثارگر - دسترسی به اطلاعات و درخواست

---

## 📖 مستندات

برای مستندات کامل، به پوشه `docs/` مراجعه کنید:
- [Architecture](docs/ARCHITECTURE.md)
- [Database Schema](docs/DATABASE.md)
- [API Endpoints](docs/API.md)
- [Setup Guide](docs/SETUP.md)

---

## 🤝 مشارکت

ما از مشارکت شما استقبال می‌کنیم! لطفاً:

1. Fork کنید
2. Branch جدید بسازید (`git checkout -b feature/amazing-feature`)
3. Commit کنید (`git commit -m 'Add amazing feature'`)
4. Push کنید (`git push origin feature/amazing-feature`)
5. Pull Request بسازید

---

## 📄 License

این پروژه تحت [MIT License](LICENSE) منتشر شده است.

---

## 📞 تماس و پشتیبانی

برای سؤالات و پشتیبانی:
- 📧 Email: support@ehsargaran.ir
- 💬 Issues: [GitHub Issues](https://github.com/alibahramic29-bit/ehsargaran-app/issues)
- 📱 Social: [@ehsargaran](https://instagram.com)

---

## 🙏 تشکر

تشکر از تمام ایثارگران که برای کشور ایثار کردند.

**ساخته شده با ❤️ برای ایثارگران**
