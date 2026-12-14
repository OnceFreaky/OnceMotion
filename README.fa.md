 <p align="center">
  **OnceMotion**<br>
  *پلاگین انیمیشن متن برای Adobe Premiere Pro*
</p>

<p align="center">
  🇮🇷 فارسی · <a href="README.md">🇬🇧 English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-555555" alt="Windows">
  <img src="https://img.shields.io/badge/Adobe-Premiere%20Pro-9999FF" alt="Premiere Pro">
  <img src="https://img.shields.io/badge/Version-1.5.1-D9B43B" alt="Version">
  <img src="https://img.shields.io/badge/Extension-CEP-333333" alt="CEP">
</p>

---

## پیش‌نمایش

### محیط اصلی و ویرایشگر مسیر

طراحی و ویرایش مسیرهای حرکتی با ابزارهای مختلف.

![ویرایشگر مسیر OnceMotion](OnceMotion-Preview-01.png)

### افکت‌ها و فیلترها

افکت‌هایی مثل CC Light Sweep، Deep Glow، Text Background و Glassmorphism.

![افکت‌های OnceMotion](OnceMotion-Preview-02.png)

### انیمیشن

تنظیم و کنترل انیمیشن متن.

![انیمیشن OnceMotion](OnceMotion-Preview-03.png)

---

## امکانات

**ویرایشگر مسیر (Path Editor)**

- طراحی مسیر با Pen، Curvature، Pencil و Shapes.
- ویرایش نقاط و دستگیره‌های Bezier.
- چرخش، تغییر اندازه و معکوس‌کردن مسیر.

**انیمیشن**

- ساخت و ترکیب انیمیشن‌های ورود و خروج.
- تنظیم سرعت، مدت‌زمان، جهت و موقعیت.
- پشتیبانی از Reverse، Loop و انواع Easing.

**افکت‌ها**

- CC Light Sweep
- Deep Glow
- Text Background
- Glassmorphism

**کتابخانه پریست‌ها (Preset Library)**

- ذخیره و حذف پریست‌های شخصی.
- Import و Export پریست‌های OnceMotion.
- امکان بررسی فایل‌های `.prfpset` پریمیر.

**ابزارهای دیگر**

- پیش‌نمایش تمام‌صفحه انیمیشن.
- نمایش و مخفی‌کردن خطوط مسیر.
- Undo و Redo.
- انتقال خروجی به تایم‌لاین Premiere Pro.

---

## خروجی و تایم‌لاین

انیمیشن به‌صورت تصاویر PNG شفاف و متناسب با تنظیمات سکانس رندر می‌شه و در محل Playhead به تایم‌لاین انتقال پیدا می‌کنه.

**توجه:** خروجی نهایی تصاویر رندرشده‌ست و متن اون در Premiere Pro قابل‌ویرایش نیست. فایل ویدیویی و صدای اصلی پروژه هم تغییری نمی‌کنن.

---

## نصب

### روش اول: نصب با ZXP Installer

۱. برنامه [ZXP Installer](https://aescripts.com/learn/zxp-installer/) رو دانلود و نصب کن.

۲. فایل `OnceMotion.zxp` رو با ZXP Installer باز کن یا داخل پنجره برنامه بکش و رها کن.

۳. بعد از اتمام نصب، Premiere Pro رو اجرا کن.

۴. از مسیر زیر پلاگین رو باز کن:

**Window → Extensions → OnceMotion**

### روش دوم: نصب دستی

۱. Premiere Pro رو ببند.

۲. پوشه `OnceMotion` رو در مسیر زیر کپی کن:

`%APPDATA%\Adobe\CEP\extensions\`

۳. مقدار `PlayerDebugMode` رو در رجیستری ویندوز روی `1` قرار بده.

مسیر نمونه:

`HKEY_CURRENT_USER\Software\Adobe\CSXS.11`

یا نسخه `.12`.

۴. پریمیر رو اجرا کن و از مسیر بالا پلاگین رو باز کن.

---

## محل ذخیره پریست‌ها

پریست‌های شخصی در فایل `user-presets.json` ذخیره می‌شن. برای انتقال اون‌ها به سیستم دیگه از Import و Export استفاده کن.

---

## نسخه

**OnceMotion 1.0.0**
