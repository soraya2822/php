# نظام التقييم الذكي للتمويل البنكي – Backend API

**الإصدار:** 1.0 – حزمة مراجعة وتطوير  
**التقنيات:** PHP 8.2+ / Laravel 12 / MySQL / Laravel Sanctum  
**النطاق:** Backend API فقط، وليس الواجهات الأمامية.

## المتطلبات
- XAMPP (Apache + MySQL) أو أي MySQL 8+.
- PHP 8.2 أو أحدث مع extensions: OpenSSL, PDO, Mbstring, Tokenizer, XML, Ctype, JSON, BCMath, Fileinfo.
- Composer 2.
- Visual Studio Code.

## التشغيل على Windows
1. فك ضغط الملف.
2. افتح مجلد `SmartBankFinancingBackend` في VS Code.
3. افتح Terminal داخل المجلد ونفذ: `composer install`
4. انسخ `.env.example` إلى `.env`.
5. أنشئ قاعدة بيانات باسم `smart_bank_financing` من phpMyAdmin.
6. نفذ: `php artisan key:generate`
7. نفذ: `php artisan migrate --seed`
8. نفذ: `php artisan serve` ثم افتح `http://127.0.0.1:8000`.

> لا تضع ملفات المشروع داخل `htdocs` بغرض تشغيل Laravel بالطريقة التقليدية؛ استخدم `php artisan serve` أثناء التطوير، أو اضبط Virtual Host لاحقًا.

## مسارات أساسية
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me` (يتطلب Bearer Token)
- `GET|POST /api/projects`
- `GET|POST /api/financing-requests`
- `POST /api/financing-requests/{id}/submit`
- `POST /api/financing-requests/{id}/documents`
- `GET /api/financing-requests/{id}/evaluations`
- `POST /api/financing-requests/{id}/evaluations/run`
- `POST /api/financing-requests/{id}/bank-reviews`
- `POST /api/financing-requests/{id}/credit-studies`
- `POST /api/financing-requests/{id}/field-visits`
- `POST /api/financing-requests/{id}/management-decisions`

كل المسارات بعد الدخول تتطلب `Authorization: Bearer TOKEN`.

## ملاحظات أمان ووظائف
- كلمة المرور تخزن كـ Hash وليس نصًا صريحًا.
- المستندات تحفظ على القرص الخاص، وليس public.
- نتيجة AI غير مفعلة؛ لا يتم اختلاق درجات أو توصيات تلقائية.
- القرار النهائي مخصص لإدارة البنك، ولا يملكه موظف التمويل أو نموذج AI.
- هذه نسخة تطوير تحتاج اختبارًا واعتمادًا قبل أي استخدام حقيقي.

راجع `docs/REVIEW_MATRIX_AR.md` لمعرفة مواءمة الجداول والواجهات وما تبقى.
