# Clothing Store E-commerce

متجر ملابس (أطفالي / رجالي / حريمي) مع لوحة تحكم.

## المتطلبات
- Node.js
- XAMPP MySQL يعمل

## إعداد قاعدة البيانات
```bash
# من مجلد المشروع أو عبر phpMyAdmin
mysql -u root < database/schema.sql
```

## تشغيل الـ Backend
```bash
cd backend
npm install
npm run dev
```
API على: http://localhost:5000

## تشغيل الـ Frontend
```bash
cd frontend
npm install
npm run dev
```
المتجر: http://localhost:3000  
دخول الأدمن: http://localhost:3000/login  
لوحة التحكم: http://localhost:3000/dashboard (بعد تسجيل الدخول)

## حساب الأدمن
- Username: `osmantalaat`
- Password: `osmantalaat1987`

ملاحظة: رابط لوحة التحكم غير ظاهر في القائمة العامة.
