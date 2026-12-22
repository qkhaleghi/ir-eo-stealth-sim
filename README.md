# ir-eo-stealth-sim
<div align="center">

# 🛩️ شبیه‌ساز پنهان‌کاری IR/EO

**ابزار تعاملی برای تخمین برد شناسایی حسگرهای فروسرخ (IR) و الکترو-اپتیکی (EO) در شرایط جوی مختلف**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![No Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen.svg)]()

🔗 **[مشاهده دموی زنده](https://github.com/qkhaleghi/ir-eo-stealth-sim/index.html)** ← *لینک را با آدرس خود جایگزین کنید*

</div>

---

## 📖 درباره پروژه

این یک وب‌اپ تک‌فایلی و کاملاً آفلاین است که به شما اجازه می‌دهد با تغییر پارامترهای جوی و تاکتیکی، **تخمین بزنید حسگرهای IR/EO در چه شرایطی بیشترین احتمال خطا یا کاهش برد را دارند**.

هدف، آموزش مفاهیم **پنهان‌کاری مدرن در برابر حسگرهای غیرفعال** است — از جمله اینکه چرا هوای ابری/مرطوب اغلب بهتر از شب صاف و سرد پنهان‌کاری می‌کند.

> ⚠️ **این ابزار صرفاً آموزشی است** و مدل آن یک تقریب ساده‌شده است، نه یک مدل عملیاتی. برای شبیه‌سازی دقیق باید از `MODTRAN` یا `py6S` استفاده شود.

---

## ✨ ویژگی‌ها

- 🎛️ **۹ پارامتر قابل تنظیم** — دما، رطوبت، ابر، بارش، دید افقی، زمان روز، ارتفاع، زاویه دید، توان موتور
- 📊 **محاسبه هم‌زمان برد IR و EO** با نمایش گرافیکی مقطع شناسایی
- 🎯 **۸ سناریوی آماده** (روز صاف، مه غلیظ، باران شدید، شب سرد صاف، صحرای گرم و…)
- 🧮 **تحلیل مؤلفه‌ها** — نمایش سهم هر عامل (خاموشی جو، کنتراست پس‌زمینه، امضای هدف، شدت نور)
- 🎨 **نمای گرافیکی زنده** روی `<canvas>` با نمایش محدوده شناسایی و وضعیت هواپیما
- 📱 **واکنش‌گرا** (Responsive) برای موبایل و دسکتاپ
- 🚫 **بدون وابستگی خارجی** — نه CDN، نه فونت آنلاین، نه فریم‌ورک
- 🌐 **کاملاً آفلاین** — فقط یک فایل HTML

---

## 🚀 استفاده

### روش ۱: اجرای محلی
```bash
# فایل را دانلود کنید و در مرورگر باز کنید
open index.html
# یا
firefox index.html