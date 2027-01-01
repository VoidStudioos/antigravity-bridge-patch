<div dir="rtl">

[English README](README.md)

# Bridge Antigravity Patch

یک اجراکننده شفاف برای ویندوز (شامل اسکریپت‌های PowerShell و فایل اجرایی تک‌فایلی .NET 8) جهت اجرای Google Antigravity از طریق یک **پراکسی محلی HTTP**. این ابزار یک نرم‌افزار آزمایشی برای عیب‌یابی شبکه است و نه ابزاری برای رفع محدودیت منطقه/حساب کاربری یا تغییر در سرویس‌های Gemini.

## چه کاری انجام می‌دهد

Bridge Antigravity Patch نصب محلی Antigravity شما را شناسایی می‌کند، در دسترس بودن پورت TCP پراکسی محلی loopback HTTP شما را بررسی می‌نماید و Antigravity را با پرچم پراکسی Chromium و متغیرهای محیطی محدود به همان پردازش (process-scoped) اجرا می‌کند — بدون تزریق DLL، بدون شنود توکن، بدون ویرایش پراکسی سراسری سیستم و بدون تغییرات دائمی در پیکربندی.

## نصب و اجرا

### نسخه آماده ویندوز (برای کاربران غیربرنامه‌نویس)

1. فایل `BridgeAntigravityPatch-win-x64.zip` را از بخش [انتشارها در گیت‌هاب (GitHub Releases)](https://github.com/VoidStudioos/antigravity-bridge-patch/releases) دانلود کنید.
2. فایل فشرده را در یک پوشه استخراج کنید.
3. در حالی که پراکسی محلی HTTP شما در حال اجراست، یکی از فایل‌های `BridgeAntigravityPatch.exe`، `bridge.ps1` یا `gui.ps1` را اجرا کنید.

### اجرا از سورس

در پوشه مخزن و در حالی که پراکسی محلی HTTP شما فعال است، PowerShell را باز کنید:

</div>

```powershell
.\bridge.ps1 -Action status -Proxy http://127.0.0.1:10809
.\bridge.ps1 -Action launch -Proxy http://127.0.0.1:10809
```

<div dir="rtl">

اگر فایل اجرایی به‌طور خودکار شناسایی نشد، مسیر آن را با پارامتر `-Exe 'C:\Path\To\Antigravity.exe'` مشخص کنید.

برای ساخت محلی فایل اجرایی .NET 8 (فایل [BUILD.md](BUILD.md) را ببینید):

</div>

```powershell
dotnet publish src/BridgeAntigravityPatch/BridgeAntigravityPatch.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o dist
```

<div dir="rtl">

## ویژگی‌های پیاده‌سازی‌شده

- شناسایی خودکار مسیرهای رایج نصب در ویندوز یا تعیین دستی مسیر با `-Exe`.
- بررسی دسترس‌پذیری پورت TCP پراکسی محلی loopback HTTP (آدرس‌های پراکسی دارای نام کاربری/رمز عبور و نقاط پایانی غیر loopback را رد می‌کند).
- اعمال پرچم پراکسی Chromium و متغیرهای محیطی صرفاً در محدوده همان پردازش.
- رابط خط فرمان PowerShell (`bridge.ps1`)، ابزار گرافیکی کمکی PowerShell (`gui.ps1`) و اجراکننده ویندوزی .NET 8 (`src/BridgeAntigravityPatch`).
- بررسی‌های پارسر PowerShell و تست‌های اولیه (`tests/smoke.ps1`).

## نحوه استفاده و محدودیت‌ها

برای مشاهده جزئیات گزینه‌های خط فرمان به [USAGE.md](USAGE.md) مراجعه کنید.

- روی تمام نسخه‌های Antigravity یا تمام پیکربندی‌های ویندوز تست نشده است.
- تنظیمات پراکسی ممکن است روی تمام پردازش‌های کمکی یا فرآیندهای ورود (login flow) اثر نگذارد.
- در دسترس بودن پورت TCP به معنای تضمین اتصال پراکسی بالادستی نیست.
- پشتیبانی از SOCKS5، نصب خودکار و رفع محدودیت منطقه‌ای حساب کاربری پیاده‌سازی نشده‌اند.

## امنیت

پیش از اجرا، اسکریپت‌ها را مطالعه کنید. از اجرای PowerShell با دسترسی مدیر (elevated) پرهیز کرده و هرگز اطلاعات محرمانه را کامیت نکنید. تنها از پراکسی محلی‌ای استفاده کنید که کنترل آن در دست شماست یا به آن اعتماد دارید.

## مشارکت

1. مخزن را Fork کنید و یک شاخه (branch) جدید برای ویژگی خود بسازید.
2. اطمینان حاصل کنید اسکریپت‌های PowerShell بدون خطا پارس می‌شوند و `tests/smoke.ps1` را اجرا کنید.
3. یک Pull Request با توضیح تغییرات خود باز کنید.

## مجوز (License)

MIT — فایل [LICENSE](LICENSE) را مشاهده کنید.

</div>
