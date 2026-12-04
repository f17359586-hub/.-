# MediCore (مدی‌کور)
نسخه‌ی آفلاین و کارکردی (Capacitor + HTML/JS) — داده‌ها در حافظه‌ی گوشی ذخیره می‌شوند. تمام داده‌ها فرضی است.

## ساخت APK بدون Android Studio
1. یک مخزن GitHub بسازید و همه‌ی فایل‌ها را آپلود کنید.
2. پوشه‌ی `.github` پنهان است و گاهی آپلود نمی‌شود. اگر تب Actions خالی بود:
   Add file → Create new file، نام: `.github/workflows/build-apk.yml`، محتوای `build-apk.yml.txt` را paste کنید.
3. تب Actions → Build APK → Run workflow (حدود ۵–۱۰ دقیقه).
4. از پایین صفحه‌ی اجرا، Artifact به نام MediCore-APK را دانلود کنید (zip حاوی app-debug.apk).

## امکانات نسخه ۲
جستجوی سراسری مبتنی بر نقش، واکسن/تصویربرداری در پرونده، مدیریت بخش‌ها توسط مدیر.

## حساب‌های آزمایشی (رمز همه 1234)
patient, patient2, doctor, doctor2, nurse, admin, reception, lab, pharmacy, emergency

## معماری و محدودیت‌ها
- UI، منطق (actions)، پرمیشن نقش‌ها (myPts/TABS/V) و دیتابیس (D → localStorage) در `www/index.html` جدا شده‌اند.
- برای نسخه‌ی واقعی: Node/Express + PostgreSQL، توکن JWT، هش رمز با bcrypt، پیامک/ایمیل واقعی، آپلود فایل. رمزها در این دمو ساده ذخیره می‌شوند.
