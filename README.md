<div align="center">

# 🎬 Jellyfin Media Server Manager & Telegram Bot

**All-in-One Automated Media Downloader, Multi-User Access Controller, Persian NFO Translator, Trailer Generator & CLI Suite for Jellyfin**

[🇺🇸 English Documentation](#-english-documentation) • [🇮🇷 مستندات فارسی](#-مستندات-فارسی)

![Platform](https://img.shields.io/badge/Platform-Debian%20%7C%20Ubuntu-blue)
![Python](https://img.shields.io/badge/Python-3.10%2B-yellow)
![Telegram](https://img.shields.io/badge/Telegram-Telethon%20MTProto-26A5E4)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

## 🇺🇸 English Documentation

### ✨ Key Features

- **High-Speed Telegram Downloader (MTProto):** Downloads large video files (up to 4 GB) and direct HTTP/HTTPS links using 8 parallel connections directly into your Jellyfin media folders.
- **Role-Based Multi-User & Sub-Admin System:** Add regular users or sub-admins via Telegram (`/settings` → **Manage Users** or `/users`) or CLI (`jellyfin -users`), assign specific folders per user, set daily file/GB quotas, and configure granular Sub-Admin permissions with an isolated `/status` view for regular users.
- **Bilingual Interface (English / Persian):** Switch the entire Telegram bot UI (`/lang` or `/settings`) and CLI output (`jellyfin -lang en|fa`) between English and Persian at any time.
- **Two-Factor Authentication (2FA):** Built-in TOTP (Google Authenticator) protection with QR code generator (`jellyfin -qrcode`) and auto-lock inactivity timeout.
- **Night Download Scheduler:** Queue downloads during off-peak hours (e.g., `02:00` to `07:00`) with one tap.
- **Automated Post-Processing Pipeline:** Persian `.nfo` plot translation + XML metadata locking (`<lockdata>true</lockdata>`) + Jellyfin DB sync, 45s lossless preview trailers (`-c copy`), custom Filimo-style web slider (`jellyfin -slider`), and hourly `Guest` watch-history cleanup.
- **Full Backup & Restore:** Single-command `.tar.gz` backup and restore (`jellyfin -backup` / `jellyfin -restore`).

### 📋 Prerequisites & 🔑 Required Credentials

1. **Prerequisites:** Debian 11/12 or Ubuntu 22.04/24.04 (`root` access), running Jellyfin server (`http://127.0.0.1:8096`), and media root directory (default `/mnt/media`).
2. **Telegram `BOT_TOKEN`:** Message **[@BotFather](https://t.me/BotFather)**, send `/newbot`, and copy the HTTP API token.
3. **Telegram `API_ID` & `API_HASH`:** Log in to **https://my.telegram.org** → **API development tools**, create an app, and copy `App api_id` and `App api_hash`.
4. **Numeric User ID (`ALLOWED_USER_ID`):** Message **[@userinfobot](https://t.me/userinfobot)** or **[@RawDataBot](https://t.me/RawDataBot)** to get your numeric ID (Main Admin).
5. **Jellyfin API Key (`JF_TOKEN`):** Open Jellyfin web dashboard → **Dashboard** → **Advanced** → **API Keys**, click **`+`**, and copy the key.

### 🚀 Installation

**Option A — One-Line Quick Install:**
```bash
bash <(curl -fsSL [https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh](https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh))
```

**Option B — Manual Download & Run:**
```bash
wget [https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh](https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh)
chmod +x install.sh && bash install.sh
```

### 💻 Terminal CLI Reference (`jellyfin`)

| Command | Description |
| :--- | :--- |
| `jellyfin -users` | List all users, roles, allowed folders, daily quotas, and permissions |
| `jellyfin -users add <ID> [Name] [f1,f2]` | Add a user with optional display name and allowed folders |
| `jellyfin -users folders <ID> <f1,f2\|all\|none>` | Update allowed folders (`all` or `none`) |
| `jellyfin -users limit <ID> <files> <gb>` | Set daily file count & GB limits (`0` = unlimited) |
| `jellyfin -users role <ID> <user\|admin> [perms]` | Set role (`user` or `admin`). Perms: `status_sys,clearguest,night,settings,users` or `all` |
| `jellyfin -users on <ID>` / `off <ID>` / `del <ID>` | Enable, disable, or delete a user account |
| `jellyfin -scan [path]` | Trigger Jellyfin library scan, wait `.nfo`, translate plots, lock XML, and build trailers |
| `jellyfin -translate [path]` | Translate `.nfo` plots to Persian, set `<lockdata>true</lockdata>`, and sync with Jellyfin DB |
| `jellyfin -trailers [movies\|shows\|on\|off]` | Extract 45s lossless trailers or toggle automatic trailer generation |
| `jellyfin -slider [apply\|status\|remove]` | Install, verify, or remove the custom Filimo-style Jellyfin web slider |
| `jellyfin -clearguest` | Immediately clear watch history for the `Guest` user |
| `jellyfin -2fa [on\|off]` / `-qrcode` | Toggle 2FA or display Google Authenticator QR code in terminal |
| `jellyfin -lock` / `-unlock` / `-timeout <min>` | Immediately lock/unlock bot session or set auto-lock idle timeout |
| `jellyfin -night [on\|off\|HH:MM HH:MM]` | Configure the off-peak night download window (e.g., `jellyfin -night 02:00 07:00`) |
| `jellyfin -config` / `-lang <en\|fa>` | Interactively edit credentials or switch CLI language |
| `jellyfin -status` / `-sys` | Show bot service status, disk usage, CPU load, RAM, and hardware temperatures |
| `jellyfin -backup [dir]` / `-restore [file]` | Create or restore a full `.tar.gz` backup of all configs, users, 2FA, and scripts |
| `jellyfin -restart` / `-logs` | Restart `jellyfin-tg-bot.service` or stream the latest bot logs |

#### Systemd Service Commands
```bash
systemctl restart jellyfin-tg-bot.service       # Restart the bot
systemctl enable --now jellyfin-tg-bot.service  # Enable auto-start at boot & start now
systemctl disable --now jellyfin-tg-bot.service # Stop & disable auto-start
systemctl is-active jellyfin-tg-bot.service     # Check if active
```

### 🤖 Telegram Bot Commands

| Command | Access | Description |
| :--- | :--- | :--- |
| `/start` | All Allowed | Main menu (Admin) or personalized welcome, allowed folders & quota (Sub-Users) |
| `/settings` | Main Admin / Permitted Sub-Admin | Interactive settings panel (Night mode, Auto-detect, NFO, Trailers, 2FA, Users, Language) |
| `/users` | Main Admin / Permitted Sub-Admin | Open User, Quota & Sub-Admin management panel directly |
| `/lang` (`/lang en` \| `/lang fa`) | All Allowed | Instantly toggle Telegram UI language between English and Persian |
| `/status` | All Allowed | Full server & queue status (Admin) or isolated personal submissions & quota (Regular Users) |
| `/night` / `/sys` / `/clearguest` | Main Admin / Permitted Sub-Admin | Night schedule, server hardware report, or Guest history cleanup |
| `/folders` | All Allowed | List accessible media directories |
| `/lock` & `/timeout <min>` | Main Admin | Lock session immediately or update auto-lock timeout |

---
---

<div dir="rtl">

## 🇮🇷 مستندات فارسی

### ✨ امکانات کلیدی

- **دانلودر پرسرعت تلگرام (MTProto):** دانلود مستقیم فایل‌های ویدئویی حجیم (تا ۴ گیگابایت) و لینک‌های مستقیم با ۸ اتصال هم‌زمان در پوشه‌های مدیای جلی‌فین.
- **مدیریت کاربران، سهمیه روزانه و ادمین‌های فرعی:** تعیین پوشه‌های مجاز اختصاصی، سقف تعداد فایل و سقف حجم دانلود روزانه (GB)، و تعریف ادمین فرعی با مجوزهای انتخابی (`/settings` ← **مدیریت کاربران** یا `/users`) به همراه صفحه `/status` ایزوله برای کاربران عادی.
- **رابط کاربری دوزبانه (فارسی / انگلیسی):** تغییر آنی زبان منوها و پیام‌های ربات با دستور `/lang` یا دکمه تغییر زبان در `/settings` (و تغییر زبان ترمینال با `jellyfin -lang fa|en`).
- **احراز هویت دو مرحله‌ای (2FA):** پشتیبانی از Google Authenticator همراه با نمایش QR Code در ترمینال (`jellyfin -qrcode`) و قفل خودکار نشست.
- **زمان‌بندی دانلود شبانه و پردازش خودکار:** صف‌بندی دانلودها در ساعات شبانه (`02:00` تا `07:00`)، ترجمه خودکار فارسی `.nfo` + قفل XML + ثبت در دیتابیس جلی‌فین، ساخت تریلر ۴۵ ثانیه‌ای (`-c copy`)، اسلایدر سفارشی فیلیمو (`jellyfin -slider`)، پاک‌سازی ساعتی مهمان (`Guest`) و بکاپ کامل (`jellyfin -backup`).

### 📋 پیش‌نیازها و 🔑 دریافت کلیدها

1. **پیش‌نیازها:** Debian 11/12 یا Ubuntu 22.04/24.04 با دسترسی `root`، سرور نصب‌شده Jellyfin (`http://127.0.0.1:8096`) و پوشه مدیا (پیش‌فرض `/mnt/media`).
2. **`BOT_TOKEN`:** ساخت ربات در **[@BotFather](https://t.me/BotFather)** (`/newbot`) و کپی کردن توکن.
3. **`API_ID` و `API_HASH`:** ورود به **[https://my.telegram.org](https://my.telegram.org)** ← **API development tools** و ساخت اپلیکیشن.
4. **`ALLOWED_USER_ID`:** دریافت آیدی عددی خود از **[@userinfobot](https://t.me/userinfobot)** یا **[@RawDataBot](https://t.me/RawDataBot)** (ادمین اصلی).
5. **`JF_TOKEN`:** در پنل وب جلی‌فین ← **Dashboard** ← **Advanced** ← **API Keys** یک کلید جدید بسازید.

### 🚀 نصب روی سرور

**روش اول — نصب سریع تک‌خطی:**
```bash
bash <(curl -fsSL [https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh](https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh))
```

**روش دوم — دانلود و اجرای دستی:**
```bash
wget [https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh](https://raw.githubusercontent.com/farhadbasati/jellyfin-tg-manager/main/install.sh)
chmod +x install.sh && bash install.sh
```

### 💻 راهنمای دستورات ترمینال (`jellyfin`)

| دستور | عملکرد |
| :--- | :--- |
| `jellyfin -users` | نمایش لیست کاربران، نقش‌ها، پوشه‌های مجاز، سهمیه روزانه و مجوزها |
| `jellyfin -users add <ID> [Name] [f1,f2]` | افزودن کاربر جدید با نام دلخواه و پوشه‌های مجاز |
| `jellyfin -users folders <ID> <f1,f2\|all\|none>` | تغییر پوشه‌های مجاز کاربر (`all` یا `none`) |
| `jellyfin -users limit <ID> <files> <gb>` | تعیین سقف تعداد فایل و حجم دانلود روزانه (`0` = نامحدود) |
| `jellyfin -users role <ID> <user\|admin> [perms]` | تنظیم نقش (`user` یا `admin`). مجوزها: `status_sys,clearguest,night,settings,users` یا `all` |
| `jellyfin -users on <ID>` / `off <ID>` / `del <ID>` | فعال، غیرفعال یا حذف کردن کاربر |
| `jellyfin -scan [path]` | اسکن کتابخانه جلی‌فین + انتظار NFO + ترجمه فارسی + قفل XML + ساخت تریلر |
| `jellyfin -translate [path]` | ترجمه فارسی خلاصه داستان `.nfo`، قفل متادیتا و همگام‌سازی دیتابیس جلی‌فین |
| `jellyfin -trailers [movies\|shows\|on\|off]` | ساخت فوری تریلر ۴۵ ثانیه‌ای یا روشن/خاموش کردن تریلر خودکار |
| `jellyfin -slider [apply\|status\|remove]` | نصب، بررسی وضعیت یا حذف اسلایدر سفارشی فیلیمو روی وب جلی‌فین |
| `jellyfin -clearguest` | پاک‌سازی فوری سابقه تماشای کاربر مهمان (`Guest`) |
| `jellyfin -2fa [on\|off]` / `-qrcode` | فعال/غیرفعال کردن 2FA یا نمایش QR Code در ترمینال |
| `jellyfin -lock` / `-unlock` / `-timeout <min>` | قفل/باز کردن نشست ربات یا تنظیم زمان قفل خودکار |
| `jellyfin -night [on\|off\|HH:MM HH:MM]` | تنظیم بازه دانلود شبانه (مثلاً `jellyfin -night 02:00 07:00`) |
| `jellyfin -config` / `-lang <en\|fa>` | ویرایش توکن‌ها و مسیرها یا تغییر زبان ترمینال |
| `jellyfin -status` / `-sys` | نمایش وضعیت سرویس، فضای دیسک، CPU، رم و دما |
| `jellyfin -backup [dir]` / `-restore [file]` | بکاپ‌گیری و بازیابی کامل `.tar.gz` از تنظیمات، کاربران، 2FA و اسکریپت‌ها |
| `jellyfin -restart` / `-logs` | ری‌استارت کردن سرویس ربات یا مشاهده زنده لاگ‌ها |

#### دستورات سرویس `systemd` ربات
```bash
systemctl restart jellyfin-tg-bot.service       # ری‌استارت کردن ربات
systemctl enable --now jellyfin-tg-bot.service  # فعال‌سازی دائم در بوت و اجرای فوری
systemctl disable --now jellyfin-tg-bot.service # توقف و غیرفعال‌سازی از بوت
systemctl is-active jellyfin-tg-bot.service     # بررسی فعال بودن سرویس (خروجی: active)
```

### 🤖 دستورات داخل ربات تلگرام

- `/start` — منوی مدیریت (ادمین) یا راهنمای اختصاصی، پوشه‌های مجاز و سهمیه (کاربران فرعی)
- `/settings` — پنل تنظیمات پیشرفته (شبانه، تشخیص خودکار، ترجمه NFO، تریلر، 2FA، مدیریت کاربران، تغییر زبان)
- `/users` — مدیریت کاربران، سهمیه روزانه و مجوزهای ادمین فرعی
- `/lang` (`/lang fa` | `/lang en`) — تغییر فوری زبان رابط کاربری ربات بین فارسی و انگلیسی
- `/status` — گزارش کامل سرور (ادمین) یا گزارش ایزوله فایل‌های ارسالی و سهمیه شخصی (کاربران عادی)
- `/night`، `/sys`، `/clearguest`، `/folders`، `/lock`، `/timeout <min>`

</div>
