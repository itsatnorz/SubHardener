<div dir="rtl">

<div align="center">

![SubHardener — اردکی که زیرنویس فارسی را درست می‌چسباند](docs/banner.gif)

# SubHardener 🦆🎬

### زیرنویس فارسی، درست و تمیز روی فیلم.

بدون حروف جدا. بدون نقطه‌ای که سرِ جمله گم شود. بدون آپلود فیلم روی سرور غریبه.

[![نسخه](https://img.shields.io/badge/version-1.3.0-f5a623?style=flat-square)](https://github.com/itsatnorz/SubHardener/releases/tag/v1.3.0)
[![لایسنس](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![پلتفرم](https://img.shields.io/badge/Windows%20%7C%20Ubuntu-2ea44f?style=flat-square)](#دانلود)
[![آفلاین](https://img.shields.io/badge/local--first%20%7C%20offline-6f42c1?style=flat-square)](#حریم-خصوصی-و-امنیت)

[English](README.md) · [دانلود](#دانلود) · [قابلیت‌ها](#قابلیت‌ها) · [CPU/GPU و Eco](#cpugpu-eco-و-duck-mode) · [ساخت از سورس](#ساخت-از-سورس)

</div>

SubHardener ویدیو و زیرنویس فارسی را می‌گیرد، زیرنویس را با FFmpeg/libass روی تصویر می‌نشاند و خروجی H.264 می‌دهد؛ فایلی که روی تلویزیون، گوشی و پخش‌کننده‌هایی که با فارسی بدقلق‌اند، خیلی راحت‌تر پخش می‌شود.

برنامه با **Rust + Tauri 2 + TypeScript** ساخته شده و رابطش فارسی و راست‌چین است.

## دانلود

نسخه ۱.۳.۰ را از [GitHub Releases](https://github.com/itsatnorz/SubHardener/releases/tag/v1.3.0) بگیرید.

| بسته | حجم | FFmpeg | مناسب برای |
|---|---:|---|---|
| Windows Lite `.exe` | ۲۵٫۲ MB | داخلی و مینیمال | بیشتر کاربران ویندوز |
| Windows Full `.exe` | ۱۲۴٫۵ MB | داخلی و کامل | فایل‌ها و کدک‌های عجیب |
| Windows Full `.msi` | ۱۷۶٫۱ MB | داخلی و کامل | نصب سازمانی ویندوز |
| Ubuntu `.deb` | ۳٫۹ MB | FFmpeg سیستمی لازم است | نصب روی Ubuntu |
| Ubuntu AppImage | ۷۸٫۵ MB | FFmpeg سیستمی لازم است | اجرای قابل‌حمل لینوکس |

نسخه‌های ویندوز FFmpeg و فونت وزیرمتن را همراه دارند. نسخه‌های Ubuntu از `ffmpeg` و `ffprobe` سیستم استفاده می‌کنند؛ باید فیلتر `subtitles`، انکودر `libx264` و AAC داشته باشند.

> نصاب‌های ویندوز هنوز امضای دیجیتال ندارند. اگر SmartScreen آمد: **More info → Run anyway**. دانلود را با `SHA256SUMS.txt` کنار Release بررسی کنید.

## قابلیت‌ها

- اتصال درست حروف فارسی، نیم‌فاصله، متن ترکیبی فارسی/انگلیسی، عدد، تاریخ و ترتیب نقطه‌گذاری.
- زیرنویس خارجی SRT، ASS، SSA، VTT و SUB و ترک زیرنویس متنی داخل ویدیو.
- نجات زیرنویس‌های UTF-8، UTF-8 BOM، UTF-16 LE/BE و Windows-1256 بدون دست‌کاری فایل اصلی.
- حفظ استایل اصلی ASS/SSA وقتی نمی‌خواهید ظاهر زیرنویس عوض شود.
- پیش‌نمایش تمام‌صفحه روی خود فیلم با تنظیم زنده اندازه، فاصله از پایین، حاشیه و رنگ‌ها.
- خروجی MP4 و MKV و پروفایل‌های Standard، TV Compatible، High Quality و Custom.
- انتخاب ترک‌های صوتی، تبدیل به استریو، تبدیل AAC و قانون دقیق کپی صدا.
- صف چندفایلی با تنظیمات جدا برای هر کار، پیشرفت، تلاش دوباره و لغو.
- فونت وزیرمتن داخلی برای رابط و زیرنویس.
- حالت تیره و روشن در رابط فارسی یک‌صفحه‌ای.

## CPU/GPU، Eco و Duck Mode

- **خودکار:** هرجا پروفایل اجازه بدهد، GPU تست‌شده را امتحان می‌کند؛ وگرنه libx264.
- **GPU:** NVENC، Quick Sync یا AMF را فقط بعد از Probe واقعی ترجیح می‌دهد و اگر نشد به CPU برمی‌گردد.
- **CPU:** همیشه libx264.
- **TV Compatible:** همیشه CPU.
- **High Quality:** در حالت خودکار CPU است و فقط با انتخاب صریح GPU می‌تواند از کارت گرافیک استفاده کند.
- **Eco Mode:** اختیاری است؛ Threadهای libx264 را محدود می‌کند، روی Presetهای سازگار Lookahead و Reference و B-frame را کم می‌کند و در ویندوز اولویت FFmpeg را پایین می‌آورد. ممکن است تبدیل طولانی‌تر شود و بدون Benchmark درصد کاهش مصرف ادعا نمی‌کنیم.
- **Duck Mode 🦆:** فقط با CSS کار می‌کند؛ بدون فایل یا کتابخانه اضافه. با دکمه اردک یا `Ctrl+Shift+D` روشن می‌شود و بعد از تبدیل، خط ممیزی اردک را نشان می‌دهد.
- زمان باقی‌مانده از نرخ پردازش اخیر حساب می‌شود تا زمان آماده‌سازی، ETA کل تبدیل را خراب نکند.

نسخه Lite ویندوز انکودر GPU ندارد و همیشه CPU است. برای GPU در ویندوز نسخه Full را بگیرید؛ در Ubuntu هم FFmpeg سیستمی باید انکودر سخت‌افزاری داشته باشد.

## تصاویر برنامه

| حالت تیره | حالت روشن |
|---|---|
| ![SubHardener در حالت تیره](docs/screenshot-dark.png) | ![SubHardener در حالت روشن](docs/screenshot-light.png) |

![پیش‌نمایش تمام‌صفحه زیرنویس](docs/screenshot-preview.png)

اسکرین‌شات‌ها رابط اصلی و پیش‌نمایش را نشان می‌دهند؛ Eco Mode و Duck Mode اضافه‌های کوچک نسخه ۱.۳.۰ هستند و ممکن است در عکس‌های قدیمی دیده نشوند.

## حریم خصوصی و امنیت

- محلی و آفلاین: بدون آپلود، حساب کاربری، تله‌متری و ردیابی.
- فایل اصلی تغییر نمی‌کند.
- خروجی موجود بازنویسی نمی‌شود؛ تبدیل اول در فایل موقت انجام و بعد اتمیک نهایی می‌شود.
- لغو تبدیل فقط فایل‌های موقت خود SubHardener را پاک می‌کند.
- FFmpeg با آرگومان مستقیم اجرا می‌شود، نه با Shell و رشته‌سازی خطرناک.
- فایل رسانه نامطمئن همچنان توسط FFmpeg Decode می‌شود؛ SubHardener خود FFmpeg را Sandbox نمی‌کند.

## ساخت از سورس

پیش‌نیازها: Rust پایدار، Node.js 22 و FFmpeg/FFprobe دارای libass، فیلتر `subtitles`، ‏`libx264` و AAC.

<div dir="ltr">

```bash
npm ci
npm run build
npm run tauri dev
```

</div>

برای بسته‌بندی ویندوز، MSVC و Windows SDK لازم است. برای Ubuntu، کتابخانه‌های سیستمی Tauri از جمله WebKitGTK 4.1 لازم‌اند.

CI روی ویندوز و اوبونتو اجرا می‌شود. با Push کردن تگ `v*`، نسخه‌های Windows Lite، Windows Full، Ubuntu ‏(.deb/AppImage) و `SHA256SUMS.txt` ساخته می‌شوند.

## مستندات

- [معماری](docs/ARCHITECTURE.md)
- [نقشه راه](docs/ROADMAP.md)
- [گزارش تست](docs/TEST_REPORT.md)
- [لایسنس‌ها](docs/LICENSING.md)
- [فونت‌های فارسی](docs/PERSIAN_FONTS.md)
- [تغییرات نسخه‌ها](CHANGELOG.md)

## لایسنس

GPL-3.0-or-later. لایسنس FFmpeg و وزیرمتن جدا هستند؛ [docs/LICENSING.md](docs/LICENSING.md) را ببینید.

<div align="center">

*ساخته‌شده با لجبازی و یک اردک. 🦆*

</div>

</div>
