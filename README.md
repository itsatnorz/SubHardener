<div dir="rtl">

<div align="center">

![SubHardener — اردکی که زیرنویس فارسی را درست می‌چسباند](docs/banner.gif)

# SubHardener 🦆🎬

### زیرنویس فارسی، درست و تمیز روی فیلم.

[![نسخه](https://img.shields.io/badge/version-1.3.0-f5a623?style=flat-square)](https://github.com/itsatnorz/SubHardener/releases/tag/v1.3.0)
[![Release](https://img.shields.io/github/v/release/itsatnorz/SubHardener?style=flat-square)](https://github.com/itsatnorz/SubHardener/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/itsatnorz/SubHardener/total?style=flat-square)](https://github.com/itsatnorz/SubHardener/releases)
[![لایسنس](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LICENSE)
[![پلتفرم](https://img.shields.io/badge/Windows%20%7C%20Ubuntu-2ea44f?style=flat-square)](#-دانلود)
[![آفلاین](https://img.shields.io/badge/local--first%20%7C%20offline-6f42c1?style=flat-square)](#-حریم-خصوصی-و-امنیت)

🇮🇷 فارسی | [🇬🇧 English](README.en.md)

⬇️ [دانلود مستقیم نسخه‌ی Lite ویندوز (v1.3.0)](https://github.com/itsatnorz/SubHardener/releases/download/v1.3.0/SubHardener_1.3.0_x64-setup-lite.exe) · [همه‌ی فایل‌های ریلیز](https://github.com/itsatnorz/SubHardener/releases/tag/v1.3.0)

</div>

فیلم رو بردم روی تلویزیون و زیرنویس فارسی شد حروفِ جدا جدا، نقطه‌ها هم رفتن اون سر جمله. SubHardener رو برای همین ساختم: فیلم و زیرنویس فارسی رو می‌دی، زیرنویس رو تمیز و درست روی خود فیلم می‌چسبونه و یه فایل H.264 تحویل می‌ده که روی تلویزیون، گوشی و پخش‌کننده‌هایی که با فارسی بدقلقن راحت پخش می‌شه.

همه‌چیز روی سیستم خودت انجام می‌شه و فیلمی جایی آپلود نمی‌شه. با Rust و Tauri 2 ساخته شده و رابطش فارسی و راست‌چینه.

## 📥 دانلود

نسخه‌ی ۱.۳.۰ را از [GitHub Releases](https://github.com/itsatnorz/SubHardener/releases/tag/v1.3.0) بگیرید.

| بسته | حجم | FFmpeg | مناسب برای |
|---|---:|---|---|
| Windows Lite `.exe` | ۲۵٫۲ MB | داخلی و مینیمال | بیشتر کاربران ویندوز |
| Windows Full `.exe` | ۱۲۴٫۵ MB | داخلی و کامل | فایل‌ها و کدک‌های عجیب |
| Windows Full `.msi` | ۱۷۶٫۱ MB | داخلی و کامل | نصب سازمانی ویندوز |
| Ubuntu `.deb` | ۳٫۹ MB | FFmpeg سیستمی لازم است | نصب روی Ubuntu |
| Ubuntu AppImage | ۷۸٫۵ MB | FFmpeg سیستمی لازم است | اجرای قابل‌حمل لینوکس |

نسخه‌های ویندوز، FFmpeg و فونت وزیرمتن را همراه دارند. نسخه‌های Ubuntu از `ffmpeg` و `ffprobe` سیستم استفاده می‌کنند و باید فیلتر `subtitles`، انکودر `libx264` و AAC را داشته باشند.

> نصاب‌های ویندوز هنوز امضای دیجیتال ندارند. اگر SmartScreen هشدار داد: **More info → Run anyway**. دانلود را با `SHA256SUMS.txt` کنار Release بررسی کنید.

## ✨ قابلیت‌ها

- حروف فارسی چسبان، نیم‌فاصله، متن ترکیبی فارسی و انگلیسی، عدد، تاریخ و ترتیب درست نقطه‌گذاری.
- پشتیبانی از زیرنویس‌های SRT، ASS، SSA، VTT و SUB و ترک زیرنویس متنی داخل ویدیو.
- خواندن درست زیرنویس‌های قدیمی (UTF-8، UTF-8 BOM، UTF-16 LE/BE و Windows-1256) بدون دست زدن به فایل اصلی.
- حفظ استایل اصلی ASS/SSA وقتی نمی‌خواهید ظاهر زیرنویس عوض شود.
- پیش‌نمایش تمام‌صفحه روی خود فیلم با تنظیم زنده‌ی اندازه، فاصله از پایین، حاشیه و رنگ‌ها.
- خروجی MP4 و MKV با پروفایل‌های Standard، TV Compatible، High Quality و Custom.
- انتخاب ترک‌های صوتی، تبدیل به استریو، تبدیل به AAC و انتخاب دقیق برای کپی کردن صدای اصلی.
- صف چندفایلی با تنظیمات جدا برای هر کار، نمایش پیشرفت، تلاش دوباره و لغو.
- فونت وزیرمتن داخلی برای رابط و زیرنویس.
- حالت تیره و روشن در یک رابط فارسی یک‌صفحه‌ای.

## ⚡ CPU/GPU و Eco و Duck Mode

- **خودکار:** هرجا پروفایل اجازه بدهد، انکودر GPU آزمایش‌شده را انتخاب می‌کند؛ وگرنه با `libx264` ادامه می‌دهد.
- **GPU:** بعد از یک آزمایش واقعی، بین NVENC، Quick Sync و AMF انتخاب می‌کند و اگر جواب نداد به CPU برمی‌گردد.
- **CPU:** همیشه `libx264`.
- **TV Compatible:** همیشه روی CPU می‌ماند.
- **High Quality:** در حالت خودکار روی CPU است و فقط وقتی خودتان GPU را انتخاب کنید از کارت گرافیک استفاده می‌کند.
- **Eco Mode:** اختیاری است. تعداد هسته‌های پردازشی `libx264` را محدود می‌کند، روی تنظیمات سازگار lookahead و reference و B-frame را پایین می‌آورد و در ویندوز اولویت FFmpeg را کم می‌کند. ممکن است تبدیل طولانی‌تر شود و تا وقتی بنچمارک واقعی نباشد، عدد صرفه‌جویی مصرف اعلام نمی‌کنیم.
- **Duck Mode 🦆:** یک تم رنگی سبک فقط با CSS است و فایل یا کتابخانه‌ی اضافه‌ای ندارد. با دکمه‌ی اردک یا `Ctrl+Shift+D` روشن می‌شود و بعد از تبدیل یک پیام کوتاه وضعیت نشان می‌دهد.
- زمان باقی‌مانده از روی سرعت اخیر تبدیل حساب می‌شود تا زمان آماده‌سازی، تخمین کل کار را به هم نریزد.

نسخه‌ی Lite ویندوز انکودر GPU ندارد و همیشه با CPU تبدیل می‌کند. برای استفاده از GPU در ویندوز نسخه‌ی Full را بگیرید؛ در Ubuntu هم FFmpeg سیستم باید انکودر سخت‌افزاری داشته باشد.

## 📸 تصاویر برنامه

| حالت تیره | حالت روشن |
|---|---|
| ![SubHardener در حالت تیره](docs/screenshot-dark.png) | ![SubHardener در حالت روشن](docs/screenshot-light.png) |

![پیش‌نمایش تمام‌صفحه زیرنویس](docs/screenshot-preview.png)

این تصاویر رابط اصلی و پیش‌نمایش را نشان می‌دهند. Eco Mode و Duck Mode از بهبودهای کوچک نسخه‌ی ۱.۳.۰ هستند و ممکن است در عکس‌های قدیمی دیده نشوند.

## 🔐 حریم خصوصی و امنیت

- همه‌چیز روی سیستم خودت انجام می‌شود: نه آپلودی هست، نه حساب کاربری، نه تله‌متری و نه ردیابی.
- فایل اصلی دست‌نخورده می‌ماند.
- خروجی قبلی بازنویسی نمی‌شود؛ تبدیل اول در فایل موقت انجام می‌شود و فقط پس از پایان موفق، جایگزین فایل نهایی می‌شود.
- لغو کردن تبدیل فقط فایل‌های موقت خود SubHardener را پاک می‌کند.
- FFmpeg مستقیم با آرایه‌ی آرگومان‌ها اجرا می‌شود، نه از طریق Shell و ساختن دستور متنی.
- فایل‌های ویدیویی نامطمئن همچنان با FFmpeg خوانده و رمزگشایی می‌شوند و SubHardener خود FFmpeg را در محیط ایزوله اجرا نمی‌کند.

## 🛠️ ساخت از سورس

پیش‌نیازها: Rust پایدار، Node.js 22 و FFmpeg/FFprobe دارای `libass`، فیلتر `subtitles`، `libx264` و AAC.

<div dir="ltr">

```bash
npm ci
npm run build
npm run tauri dev
```

</div>

برای بسته‌بندی ویندوز به MSVC و Windows SDK نیاز است و برای Ubuntu به کتابخانه‌های سیستمی Tauri (از جمله WebKitGTK 4.1).

CI روی ویندوز و اوبونتو اجرا می‌شود. با انتشار تگ `v*`، بسته‌های Windows Lite، Windows Full، Ubuntu (`.deb`/AppImage) و `SHA256SUMS.txt` به‌صورت خودکار ساخته می‌شوند.

## 📚 مستندات

- [معماری](docs/ARCHITECTURE.md)
- [نقشه راه](docs/ROADMAP.md)
- [گزارش تست](docs/TEST_REPORT.md)
- [لایسنس‌ها](docs/LICENSING.md)
- [فونت‌های فارسی](docs/PERSIAN_FONTS.md)
- [تغییرات نسخه‌ها](CHANGELOG.md)

## 📄 لایسنس

GPL-3.0-or-later. لایسنس FFmpeg و وزیرمتن جدا هستند؛ [docs/LICENSING.md](docs/LICENSING.md) را ببینید.

<div align="center">

*ساخته‌شده با لجبازی و یک اردک. 🦆*

</div>

</div>
