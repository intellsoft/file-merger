<div align="center">

# 🔀 File Merger — ادغام‌گر آنلاین فایل‌ها

**Merge CSV, Excel & text files — 100% in your browser | ادغام فایل‌ها، صددرصد در مرورگر**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Single File](https://img.shields.io/badge/single--file-HTML-E34F26)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![Persian / RTL](https://img.shields.io/badge/Persian-RTL--ready-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange)

[فارسی](#fa) • [English](#en) • [🌐 Live Demo](https://intellsoft.ir/tools/file-merger/)

</div>

---

<div dir="rtl" id="fa">

## فارسی

**ادغام‌گر آنلاین فایل‌های CSV، اکسل (xlsx) و متنی** — یک وب‌اپلیکیشن **تک‌فایل** و **بدون هیچ وابستگی خارجی یا CDN** که تمام پردازش‌ها را **صددرصد داخل مرورگر کاربر** انجام می‌دهد. هیچ فایلی به هیچ سروری آپلود نمی‌شود؛ حتی پس از بارگذاری صفحه می‌توانید اینترنت را قطع کنید! ✈️

🔗 **دموی آنلاین:** [intellsoft.ir/tools/file-merger](https://intellsoft.ir/tools/file-merger/)

### ✨ ویژگی‌ها

- 📥 **ورودی چندگانه:** فایل‌های `CSV`، `TSV`، `TXT` و `XLSX` با Drag & Drop، تغییر ترتیب و حذف تکی
- 🔀 **سه روش ادغام:**
  - **زیرهم‌گذاری هوشمند** — تطبیق خودکار ستون‌های هم‌نام (حتی با ترتیب متفاوت)
  - **زیرهم‌گذاری ساده** — بر اساس موقعیت ستون‌ها
  - **ادغام با ستون کلید (Full Join)** — ترکیب ردیف‌های دارای کلید مشترک در یک ردیف
- 📤 **خروجی متنوع:** CSV (با BOM اختیاری)، Excel با **شیت راست‌به‌چپ و ردیف عنوان فریزشده**، TXT و JSON
- 🧠 **موتور بومی اکسل:** خواندن و نوشتن `xlsx` (ZIP + XML) از صفر — بدون SheetJS یا PapaParse؛ پشتیبانی از Shared Strings، سلول‌های پراکنده، تاریخ‌ها (فرمت‌های داخلی و سفارشی) و چند شیت
- 🌍 **فارسی و لاتین همزمان:** تشخیص خودکار انکودینگ `UTF-8 / UTF-16 / Windows-1256`، تشخیص خودکار جداکننده (`,` `;` `Tab` `|`)، یکسان‌سازی «ی/ک» عربی و فارسی در تطبیق ستون‌ها، جهت صحیح هر سلول با `dir="auto"`
- 🧹 **پاک‌سازی داده:** حذف ردیف‌های خالی، Trim فاصله‌ها، حذف ردیف‌های تکراری
- 👁 **پیش‌نمایش زنده:** جدول ۵۰ ردیف اول + آمار کامل + کپی خروجی در کلیپ‌بورد
- 🌗 **تم تاریک/روشن** با احترام به ترجیح سیستم و **ذخیره تنظیمات** در `localStorage`
- 📱 **کاملاً واکنش‌گرا** (موبایل/تبلت/دسکتاپ) + دسترس‌پذیری (کیبورد، ARIA، reduced-motion)
- 🔎 **سئوی کامل:** متا، Open Graph و سه اسکیمای JSON-LD (WebApplication ،FAQPage ،BreadcrumbList)
- ⚡ **بدون Build و بدون سرور:** اجرا از `file://`، هاست اشتراکی، GitHub Pages و…

### 📊 فرمت‌های پشتیبانی‌شده

| فرمت | ورودی | خروجی |
|---|:---:|:---:|
| CSV | ✅ | ✅ (BOM اختیاری) |
| Excel (xlsx) | ✅ | ✅ (شیت RTL + عنوان فریز) |
| TXT / TSV | ✅ | ✅ (جداکننده Tab) |
| JSON | — | ✅ |
| xls (قدیمی) | ❌ | ❌ |

### 🚀 اجرای سریع

فایل `index.html` را دانلود کنید و در مرورگر باز کنید — تمام! هیچ نصب، Build یا سروری لازم نیست.

### 📦 انتشار روی GitHub Pages

۱. این ریپو را Fork کنید یا فایل `index.html` را در ریپوی خود قرار دهید.
۲. به **Settings → Pages** بروید و **Deploy from a branch** را با شاخهٔ `main` و پوشهٔ `/ (root)` انتخاب کنید.
۳. پس از حدود یک دقیقه، ابزار روی آدرس `https://USERNAME.github.io/file-merger/` در دسترس است.

> 💡 روی هاست اشتراکی هم کافی است همین یک فایل را در هر پوشه‌ای آپلود کنید.

### 🌐 پشتیبانی مرورگرها

خواندن/نوشتن `xlsx` از API بومی `DecompressionStream` استفاده می‌کند: **Chrome/Edge 103+**، **Firefox 113+**، **Safari 16.4+**. فایل‌های CSV و TXT در همهٔ مرورگرهای مدرن کار می‌کنند. فرمت قدیمی `xls` پشتیبانی نمی‌شود و باید به `xlsx` یا CSV تبدیل شود.

### 🔒 حریم خصوصی

بدون سرور، بدون آنالیتیکس، بدون ترکینگ. فایل‌های شما هرگز دستگاهتان را ترک نمی‌کنند.

### 🗺 نقشه راه

- [ ] الحاق ستونی (Column-wise Append)
- [ ] خروجی SQL INSERT
- [ ] ذخیرهٔ پروفایل‌های ادغام
- [ ] ورودی Paste از کلیپ‌بورد

### 🤝 مشارکت

Issue و Pull Request خوش‌آمد است! برای تغییرات بزرگ، ابتدا یک Issue باز کنید.

### 📄 مجوز

[MIT](LICENSE) © [IntellSoft](https://intellsoft.ir)

### 💼 دربارهٔ سازنده

ساخته‌شده با ❤️ توسط **[اینتل‌سافت (IntellSoft)](https://intellsoft.ir)** — ابزارهای آنلاین، افزونه‌های حرفه‌ای وردپرس و ووکامرس و راهکارهای هوشمند نرم‌افزاری.

</div>

---

<div id="en">

## English

**File Merger** is a **single-file**, **zero-dependency** web app (no CDN, no libraries, no build step) that merges CSV, Excel (`xlsx`) and text files **entirely inside your browser**. Your files never leave your device — it even works offline after the page loads! ✈️

🔗 **Live demo:** [intellsoft.ir/tools/file-merger](https://intellsoft.ir/tools/file-merger/)

### ✨ Features

- 📥 **Multi-file input:** `CSV`, `TSV`, `TXT`, `XLSX` with drag & drop, reordering and per-file removal
- 🔀 **Three merge modes:**
  - **Smart append** — matches columns by header name (even in different orders)
  - **Positional append** — stacks columns by position
  - **Key-based merge (Full Join)** — combines rows sharing the same key into one row
- 📤 **Multiple outputs:** CSV (optional BOM), Excel with an **RTL sheet & frozen header row**, TXT (tab-delimited) and JSON
- 🧠 **Native Excel engine:** `xlsx` reading/writing (ZIP + XML) implemented from scratch — no SheetJS or PapaParse; supports shared strings, sparse cells, dates (built-in & custom formats) and multi-sheet workbooks
- 🌍 **Persian + Latin ready:** auto-detects `UTF-8 / UTF-16 / Windows-1256` encodings and `,` `;` `Tab` `|` delimiters, normalizes Arabic/Persian «ی/ک» variants when matching headers, per-cell `dir="auto"`
- 🧹 **Data cleanup:** drop empty rows, trim cells, deduplicate rows
- 👁 **Live preview:** first 50 rows + full stats + copy-to-clipboard
- 🌗 **Dark/light theme** (respects system preference) and **settings persistence** via `localStorage`
- 📱 **Fully responsive** (mobile/tablet/desktop) + accessible (keyboard, ARIA, reduced-motion)
- 🔎 **Complete SEO:** meta tags, Open Graph and three JSON-LD schemas (WebApplication, FAQPage, BreadcrumbList)
- ⚡ **No build, no server:** runs from `file://`, shared hosting, GitHub Pages, anywhere

### 📊 Supported formats

| Format | Input | Output |
|---|:---:|:---:|
| CSV | ✅ | ✅ (optional BOM) |
| Excel (xlsx) | ✅ | ✅ (RTL sheet + frozen header) |
| TXT / TSV | ✅ | ✅ (tab-delimited) |
| JSON | — | ✅ |
| xls (legacy) | ❌ | ❌ |

### 🚀 Quick start

Download `index.html` and open it in your browser — that's it. No install, no build, no server.

### 📦 Deploy to GitHub Pages

1. Fork this repo (or drop `index.html` into your own repo).
2. Go to **Settings → Pages** and choose **Deploy from a branch** → `main` → `/ (root)`.
3. In about a minute, your tool is live at `https://USERNAME.github.io/file-merger/`.

> 💡 On shared hosting, just upload this single file to any folder.

### 🌐 Browser support

`xlsx` reading/writing uses the native `DecompressionStream` API: **Chrome/Edge 103+**, **Firefox 113+**, **Safari 16.4+**. CSV/TXT work in every modern browser. Legacy `xls` is not supported — convert it to `xlsx` or CSV first.

### 🔒 Privacy

No server, no analytics, no tracking. Your files never leave your device.

### 🗺 Roadmap

- [ ] Column-wise append
- [ ] SQL INSERT export
- [ ] Saved merge profiles
- [ ] Paste-from-clipboard input

### 🤝 Contributing

Issues and PRs are welcome! For major changes, please open an issue first.

### 📄 License

[MIT](LICENSE) © [IntellSoft](https://intellsoft.ir)

### 💼 About the maker

Built with ❤️ by **[IntellSoft](https://intellsoft.ir)** — online tools, professional WordPress & WooCommerce plugins, and smart software solutions.

</div>
