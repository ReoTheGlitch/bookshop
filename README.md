# 📚 مكتبة النور — دليل التثبيت

## المتطلبات
- PHP 8.0+
- MySQL 5.7+ أو MariaDB 10.3+
- Apache مع mod_rewrite (أو XAMPP / WAMP)

---

## خطوات التثبيت

### 1. إنشاء قاعدة البيانات
افتح phpMyAdmin أو MySQL CLI وشغّل:
```sql
SOURCE library.sql;
```

### 2. ضبط الاتصال
افتح ملف `api/config.php` وعدّل:
```php
define('DB_HOST', 'localhost');   // عنوان الخادم
define('DB_NAME', 'library_db'); // اسم قاعدة البيانات
define('DB_USER', 'root');        // اسم المستخدم
define('DB_PASS', '');            // كلمة المرور
```

### 3. رفع الملفات
- ارفع كل الملفات على الـ hosting
- تأكد إن `mod_rewrite` شغّال (موجود في `.htaccess`)

### 4. تشغيل محلي (XAMPP)
1. انسخ المجلد في `C:\xampp\htdocs\library`
2. افتح `http://localhost/library`

---

## بيانات الدخول الافتراضية
| | |
|---|---|
| **البريد** | admin@admin.com |
| **كلمة المرور** | admin123 |

> ⚠️ **مهم:** غيّر كلمة مرور الأدمن فور التثبيت!

---

## هيكل المشروع
```
library/
├── api/
│   ├── config.php      ← إعدادات قاعدة البيانات
│   ├── index.php       ← الـ API الرئيسي (CRUD)
│   └── login.php       ← تسجيل الدخول الآمن
├── css/
│   └── style.css
├── js/
│   └── core.js         ← التواصل مع PHP API
├── library.sql         ← قاعدة البيانات
├── .htaccess
├── index.html
├── books.html
├── book.html
├── borrow.html
├── dashboard.html
├── admin.html
├── login.html
├── register.html
├── profile.html
└── rules.html
```

---

## الجداول في MySQL
| الجدول | الوصف |
|---|---|
| `users` | المستخدمون والأدمن |
| `categories` | تصنيفات الكتب |
| `books` | الكتب والنسخ المتاحة |
| `borrows` | طلبات الاستعارة |
| `waitlist` | قوائم الانتظار |
| `notifications` | الإشعارات |
