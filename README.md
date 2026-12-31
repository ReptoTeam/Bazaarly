# Bazaarly

> مارکت‌پلیس چندفروشنده‌ای — پروژه‌ای از تیم برنامه‌نویسی **رپتو (Repto Team)**

## فارسی

### معرفی
**Bazaarly** یک پلتفرم تجارت الکترونیک چندفروشنده‌ای (Multi-Vendor Marketplace) است که فروشگاه مشتری، پنل فروشندگان و پنل مدیریت را در یک سامانه یکپارچه کنار هم قرار می‌دهد. مشتری‌ها می‌توانند محصولات فروشندگان مختلف را ببینند، خرید کنند و با فروشنده در ارتباط باشند؛ فروشندگان محصولات و سفارش‌های خود را مدیریت می‌کنند و مدیر سامانه بر کل بازار نظارت دارد.

### قابلیت‌ها
- فروشگاه مشتری: صفحه اصلی، دسته‌بندی‌ها، جستجو، صفحه محصول، نظرات و امتیازدهی
- سبد خرید، لیست علاقه‌مندی، ثبت سفارش و پرداخت آنلاین با Stripe یا پرداخت در محل
- پنل فروشنده: مدیریت محصولات، تخفیف‌ها، سفارش‌ها، پرداخت‌ها و پروفایل
- پنل مدیریت: مدیریت فروشندگان، دسته‌بندی‌ها، سفارش‌ها و درخواست‌های پرداخت
- چت بلادرنگ بین مشتری، فروشنده و مدیر با Socket.io
- احراز هویت و کنترل دسترسی بر اساس نقش (مشتری، فروشنده، مدیر)
- آپلود و مدیریت تصاویر محصولات با Cloudinary

### تکنولوژی‌ها
- **Backend:** Node.js، Express، MongoDB و Mongoose، JWT، Socket.io، Stripe، Cloudinary
- **Frontend فروشگاه:** React، Redux Toolkit، React Router، Tailwind CSS
- **Dashboard:** React، Redux Toolkit، ApexCharts، Tailwind CSS

### ساختار پروژه
```text
Bazaarly/
├── backend/    # API و منطق سرور (Express + MongoDB)
├── frontend/   # فروشگاه مشتری (React)
└── dashboard/  # پنل فروشنده و مدیریت (React)
```

### اجرا
پیش‌نیاز: Node.js و یک دیتابیس MongoDB.

1. در پوشه `backend` فایل `.env` را بر اساس `.env.example` بسازید، سپس:
   ```bash
   cd backend && npm install && npm run server
   ```
2. فروشگاه مشتری:
   ```bash
   cd frontend && npm install && npm start
   ```
3. پنل فروشنده و مدیریت:
   ```bash
   cd dashboard && npm install && npm start
   ```

متغیرهای محیطی بک‌اند در `backend/.env.example` آمده است.

---

## English

### Overview
**Bazaarly** is a multi-vendor e-commerce marketplace that brings together a customer storefront, seller dashboards, and an admin panel in one integrated platform. Customers can browse products from different sellers, place orders, and chat with sellers; sellers manage their products and orders; and the platform admin oversees the whole marketplace.

### Features
- Customer storefront: home page, categories, search, product pages, reviews and ratings
- Cart, wishlist, checkout, and online payment with Stripe or cash on delivery
- Seller dashboard: products, discounts, orders, payments, and profile management
- Admin panel: sellers, categories, orders, and payment requests
- Real-time chat between customers, sellers, and admin with Socket.io
- Role-based authentication and authorization (customer, seller, admin)
- Product image uploads and management with Cloudinary

### Tech Stack
- **Backend:** Node.js, Express, MongoDB with Mongoose, JWT, Socket.io, Stripe, Cloudinary
- **Storefront:** React, Redux Toolkit, React Router, Tailwind CSS
- **Dashboard:** React, Redux Toolkit, ApexCharts, Tailwind CSS

### Project Structure
```text
Bazaarly/
├── backend/    # API and server logic (Express + MongoDB)
├── frontend/   # Customer storefront (React)
└── dashboard/  # Seller and admin dashboard (React)
```

### Getting Started
Prerequisites: Node.js and a MongoDB database.

1. Create `backend/.env` based on `backend/.env.example`, then run:
   ```bash
   cd backend && npm install && npm run server
   ```
2. Customer storefront:
   ```bash
   cd frontend && npm install && npm start
   ```
3. Seller and admin dashboard:
   ```bash
   cd dashboard && npm install && npm start
   ```

---

ساخته‌شده توسط **تیم برنامه‌نویسی رپتو** — توسعه وب‌سایت و وب‌اپلیکیشن، از طراحی و فرانت‌اند تا بک‌اند و دیتابیس.
Built by **Repto Team** — full-stack website and web application development, from design and frontend to backend and database.

GitHub: https://github.com/ReptoTeam · Email: reptoteam@gmail.com
