<div align="center">

<img src="docs/assets/rasa-hero.jpg" alt="Rasa — Rich Post Studio. Create, preview, publish." width="100%" />

<br />

### ایده‌ات را بساز. جزئیاتش را ببین. با رِسا منتشرش کن.

استودیوی فارسیِ طراحی و انتشار پیام‌های ریچ تلگرام؛<br />
از یک بلوک ساده تا یک تجربهٔ تعاملی، در یک محیط یکپارچه.

[![Open Bot](https://img.shields.io/badge/OPEN%20BOT-%40RasaRichBot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/RasaRichBot)
[![Mini App](https://img.shields.io/badge/MINI%20APP-OPEN%20STUDIO-36DDBB?style=for-the-badge&logo=telegram&logoColor=07151A)](https://rich-post-bot.4lisarani-1.workers.dev/app)

<sub>TELEGRAM MINI APP &nbsp; ✦ &nbsp; CLOUDFLARE WORKERS &nbsp; ✦ &nbsp; PERSIAN FIRST</sub>

<br />

[امکانات](#features) &nbsp; · &nbsp; [استودیوی ریچ](#rich-studio) &nbsp; · &nbsp; [معماری](#architecture) &nbsp; · &nbsp; [شروع](#quick-start) &nbsp; · &nbsp; [مستندات](#docs)

</div>

<br />

<a name="features"></a>
## ✦ رِسا در یک نگاه

رِسا فقط یک ویرایشگر متن نیست؛ **یک مسیر کامل برای ساخت، پیش‌نمایش و انتشار** است. مینی‌اپ فارسی، ابزارهای اصلی رسا و استودیوی ریچ پیشرفته کنار هم قرار گرفته‌اند تا ساخت پست از ایده تا انتشار در یک جا انجام شود.

<table dir="rtl">
<tr dir="rtl"><th dir="rtl" align="right">🧱 بوم فضایی</th><th dir="rtl" align="right">👁 پیش‌نمایش زنده</th></tr>
<tr dir="rtl"><td dir="rtl" align="right">پست را با بلوک‌های قابل ویرایش و جابه‌جایی بچین؛ بدون اینکه مجبور باشی از صفر HTML بنویسی.</td><td dir="rtl" align="right">تغییر هر بخش را ببین و نمای موبایل یا دسکتاپ و فضای کانال، گروه یا پیوی را بررسی کن.</td></tr>
<tr dir="rtl"><th dir="rtl" align="right">✦ ریچ + HTML</th><th dir="rtl" align="right">↗ انتشار واقعی</th></tr>
<tr dir="rtl"><td dir="rtl" align="right">ابزارهای پیشرفتهٔ ریچ در کنار ویرایشگر HTML، نه در یک محصول جداگانه.</td><td dir="rtl" align="right">رندر نهایی، انتخاب مقصد، مرور پست و ارسال به پیوی خودت یا کانال متصل.</td></tr>
<tr dir="rtl"><th dir="rtl" align="right">◷ پیش‌نویس و زمان‌بندی</th><th dir="rtl" align="right">◈ ابزارهای رسا</th></tr>
<tr dir="rtl"><td dir="rtl" align="right">ایده‌ها را ذخیره کن و از مسیر زمان‌بندی رسا برای برنامه‌ریزی استفاده کن.</td><td dir="rtl" align="right">قالب‌های تعاملی، برند، اتصال کانال، واردات، هوش مصنوعی و نسخهٔ اختصاصی.</td></tr>
</table>

<br />

## ◉ نگاهی به رسا

<div align="center">
<table dir="rtl" width="100%">
<tr dir="rtl">
<td dir="rtl" align="center" width="50%"><img src="docs/assets/rasa-home-user.jpg" width="100%" alt="صفحهٔ اصلی مینی‌اپ رسا" /><br /><sub>صفحهٔ اصلی</sub></td>
<td dir="rtl" align="center" width="50%"><img src="docs/assets/rasa-blocks-user.jpg" width="100%" alt="انتخاب بلوک و پیش‌نمایش جدول" /><br /><sub>انتخاب بلوک</sub></td>
</tr>
</table>
</div>

<br />

## ◇ ساختن، با جزئیات

### 🧱 ویرایشگر بلوکی

متن، عنوان، فهرست، جدول، نقل‌قول، بخش بازشونده، کد، فرمول و جداکننده را کنار هم قرار بده. ترتیب و محتوای بلوک‌ها قابل ویرایش است و برای کار دقیق‌تر می‌توانی از حالت **HTML** استفاده کنی.

- **رسانه در خود بلوک:** انتخاب عکس، ویدیو، صدا یا فایل از دستگاه، بدون مسیر جداگانهٔ گالری.
- **دکمه‌های ریچ:** ساخت ردیف‌های دکمه، لینک و گزینه‌های مرتبط با پیام.
- **پیش‌نمایش بخش‌ها:** تغییرات متن و تنظیمات را پیش از رفتن به مرحلهٔ انتشار بررسی کن.
- **کنترل ویرایش:** افزودن، جابه‌جایی و حذف بلوک، به‌همراه بازگشت و تکرار تغییرات.

### 👁 پیش‌نمایش و خروجی

نمای گوشی و دسکتاپ، تصویری از ترکیب محتوا در فضاهای مختلف تلگرام می‌دهد. پیش‌نمایش شبیه‌سازی رابط است؛ نمایش نهایی می‌تواند با نسخهٔ تلگرام و نوع محتوای ارسالی متفاوت باشد.

خروجی HTML و ابزارهای تولید کد برای استفادهٔ پیشرفته در دسترس‌اند؛ برای انتشار معمولی لازم نیست با کد کار کنی.

<br />

<a name="rich-studio"></a>
## ✧ استودیوی ریچ پیشرفته

هشت مجموعهٔ ابزار، کنار همان بومی که پستت را در آن می‌سازی:

<table dir="rtl">
<tr dir="rtl"><th dir="rtl" align="right">مجموعه</th><th dir="rtl" align="right">چه کاری برایت انجام می‌دهد؟</th></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۱ · متن و تایپوگرافی</b></td><td dir="rtl" align="right">ویرایش فارسی، سبک‌های متنی، مورس، اثر انگشت متنی و بیلبورد بریل.</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۲ · بلوک‌های پیشرفته</b></td><td dir="rtl" align="right">محتوای چندعمقی، ابزار جدول، تقسیم متن بلند و خروجی Telegraph.</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۳ · طراحی گرافیک</b></td><td dir="rtl" align="right">ساخت کارت تصویری، قالب‌های گرافیکی و ابزارهای سادهٔ ویرایش تصویر.</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۴ · صدا و ویس</b></td><td dir="rtl" align="right">ابزار ضبط، نمایش موج صدا و آماده‌سازی خروجی صوتی در مرورگر.</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۵ · لینک، QR و فلو</b></td><td dir="rtl" align="right">ساخت QR واقعی، لینک عمیق، ابزار دکمه و طراحی سناریوی تعاملی.</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۶ · برند و مدیریت</b></td><td dir="rtl" align="right">بازرس خوانایی، پیش‌نمایش اعلان، تاریخچه و تقویم محلی شمسی.</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۷ · آزمایشگاه ریچ</b></td><td dir="rtl" align="right">نمونه‌ها و ابزارهای بررسی قابلیت‌های Bot API و خروجی کد.</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><b>۰۸ · بازیابی و AI</b></td><td dir="rtl" align="right">واردکردن ساختار محتوا به بوم و ابزارهای کمک‌نویس هوش مصنوعی.</td></tr>
</table>

<sub>بعضی ابزارها خروجی، پیش‌نمایش یا شبیه‌ساز می‌سازند؛ نام ابزار به‌تنهایی به معنی فعال‌بودن سرویس خارجی یا انتشار خودکار نیست.</sub>

<div align="center">
<table dir="rtl" width="100%">
<tr dir="rtl">
<td dir="rtl" align="center" width="33%"><img src="docs/assets/rasa-rich-tools-user.jpg" width="100%" alt="ابزارهای ریچ رسا" /><br /><sub>ابزارها</sub></td>
<td dir="rtl" align="center" width="33%"><img src="docs/assets/rasa-rich-sections-user.jpg" width="100%" alt="مجموعه‌های استودیوی ریچ" /><br /><sub>مجموعه‌ها</sub></td>
<td dir="rtl" align="center" width="33%"><img src="docs/assets/rasa-rich-examples-user.jpg" width="100%" alt="نمونه‌های ریچ" /><br /><sub>نمونه‌ها</sub></td>
</tr>
</table>
</div>

<br />

## ◈ ابزارهای اصلی رسا

### 📤 انتشار و اتصال کانال

مسیر اصلی انتشار چهار گام دارد: **آماده‌سازی ← انتخاب مقصد ← مرور نهایی ← انتشار**. مقصد می‌تواند پیوی خود کاربر یا کانالی باشد که به رسا متصل شده است. پیش از ارسال به کانال، دسترسی‌ها بررسی می‌شوند و نتیجهٔ ارسال نمایش داده می‌شود.

### 🗂 پیش‌نویس، قالب و برند

پیش‌نویس‌ها برای ادامهٔ کار ذخیره می‌شوند؛ قالب‌ها شروع دوباره را سریع‌تر می‌کنند و بخش برند برای نگهداری هویت و اجزای تکرارشوندهٔ محتواست. مدیریت کانال‌ها، واردات و دوستان هم از **منوی اصلی رسا** در دسترس‌اند.

### ◷ زمان‌بندی

از بخش زمان‌بندی رسا مقصد و زمان انتشار را انتخاب کن و کارها را مدیریت کن. پردازش زمان‌بندی به پیکربندی Worker و Cron وابسته است. **تقویم داخل استودیوی ریچ محلی است** و به‌تنهایی پست زمان‌بندی‌شده نمی‌فرستد.

### 🧩 تعامل و محتوای پویا

در بخش قالب‌های تعاملی، فرم‌هایی برای **نظرسنجی، پست چندحالته و اسلایدشو** وجود دارد. مینی‌گیم دوز و ابزارهای داده و سناریو هم در استودیو دیده می‌شوند. در کد پروژه، ماژول‌هایی برای پست جمعی، کاروسل، پوشش زنده و صفحهٔ فرود نیز وجود دارد؛ در دسترس‌بودن و رفتار هر قابلیت به تنظیمات و پشتیبانی تلگرام وابسته است.

### ✨ هوش مصنوعی و نسخهٔ اختصاصی

ابزارهای AI برای کمک به تولید یا بازسازی محتوا در دسترس‌اند؛ بسته به تنظیمات می‌توان از سرویس متصل یا Workers AI استفاده کرد. بخش نسخهٔ اختصاصی و پل MCP مسیر جداگانه‌ای برای کار با ورکر و ابزارهای شخصی ارائه می‌دهد.

> 🔒 **اموجی پرمیوم** موقتاً قفل است.

<br />

<a name="architecture"></a>
## ⌘ معماری شاخه‌ای

مینی‌اپ، ربات و کارهای زمان‌بندی‌شده روی لایهٔ Worker به هم می‌رسند؛ وضعیت و داده‌ها از مسیرهای خودشان نگهداری می‌شوند.

```mermaid
flowchart TB
    U["User"] --> TG["Telegram"]
    TG --> APP["Mini App · /app"]
    TG --> HOOK["Bot webhook"]

    APP --> EDIT["Block editor + Rich studio"]
    APP --> TOOLS["Original Rasa tools"]
    EDIT --> API["Worker · session + API"]
    TOOLS --> API
    HOOK --> CORE["Bot + interaction handlers"]
    API --> PUB["Render → verify → publish"]
    CORE --> PUB
    PUB --> BOT["Telegram Bot API"]
    BOT --> DEST["Private chat / channel"]

    API --> KV[("KV · app data")]
    API --> STATE[("Durable Object · state")]
    CORE --> STATE
    CRON["Cron trigger"] --> JOBS["Scheduled jobs"]
    JOBS --> BOT
    API -.-> AI["Workers AI / configured provider"]

    classDef entry fill:#112633,stroke:#37c8e7,color:#e7fbff,stroke-width:1px;
    classDef core fill:#102d2b,stroke:#40e5bd,color:#eafff9,stroke-width:1px;
    classDef store fill:#22203b,stroke:#9b8ef2,color:#f2f0ff,stroke-width:1px;
    class U,TG,APP,HOOK,DEST entry;
    class EDIT,TOOLS,API,CORE,PUB,BOT,CRON,JOBS,AI core;
    class KV,STATE store;
```

### ↗ مسیر یک پست

`Mini App` → احراز هویت → آماده‌سازی رسانه و رندر → بررسی مقصد → `sendRichMessage` → نتیجهٔ تلگرام

فایل محلی پیش از انتشار آپلود و برای ارسال ریچ آماده می‌شود؛ اگر ارسال تأیید نشود، مسیر انتشار خطا را نمایش می‌دهد. پیش‌نمایش ظاهری جای نتیجهٔ واقعی تلگرام را نمی‌گیرد.

### ⌁ مسیرهای اصلی

<table dir="rtl">
<tr dir="rtl"><th dir="rtl" align="right">مسیر</th><th dir="rtl" align="right">نقش</th></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">GET /app</code></td><td dir="rtl" align="right">رابط مینی‌اپ؛ بوم، پیش‌نمایش و استودیوی ریچ</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">GET /rasa-tools-v2</code></td><td dir="rtl" align="right">ابزارهای اصلی رسا در محیط یکپارچهٔ مینی‌اپ</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">/api/session</code><br /><code dir="ltr">/api/context</code></td><td dir="rtl" align="right">نشست و اطلاعات اولیهٔ حساب</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">/api/render</code><br /><code dir="ltr">/api/publish</code></td><td dir="rtl" align="right">آماده‌سازی و انتشار پیام</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">/api/media/upload</code><br /><code dir="ltr">/api/draft/*</code></td><td dir="rtl" align="right">آماده‌سازی رسانه و پیش‌نویس‌ها</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">/api/channel/*</code><br /><code dir="ltr">/api/schedule/*</code></td><td dir="rtl" align="right">اتصال مقصد و مدیریت زمان‌بندی</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">/api/interactive/*</code><br /><code dir="ltr">/api/ai/*</code></td><td dir="rtl" align="right">ابزارهای تعاملی و هوش مصنوعی</td></tr>
<tr dir="rtl"><td dir="rtl" align="right"><code dir="ltr">/telegram/webhook</code></td><td dir="rtl" align="right">دریافت رویدادهای ربات و دکمه‌ها از تلگرام</td></tr>
</table>

### 🔐 امنیت و داده‌ها

- **نشست:** درخواست مینی‌اپ با دادهٔ امضاشدهٔ تلگرام آغاز می‌شود و درخواست‌های بعدی از توکن نشست استفاده می‌کنند.
- **مقصد:** انتشار به کانال نیازمند دسترسی مناسب کاربر و ربات است.
- **ذخیره‌سازی:** KV برای داده‌ها و دارایی‌ها و Durable Object برای بخش‌هایی از وضعیت استفاده می‌شوند؛ زمان‌بندی به Cron وابسته است.
- **سکرت‌ها:** توکن ربات، کلیدها و سکرت وبهوک باید در تنظیمات امن محیط نگهداری شوند، نه در مخزن.

<br />

<a name="quick-start"></a>
## ↗ شروع به کار

### برای ساخت اولین پست

**۱.** [@RasaRichBot](https://t.me/RasaRichBot) را باز کن و مینی‌اپ را اجرا کن.  
**۲.** در بخش **ساخت** بلوک‌ها، رسانه و دکمه‌ها را اضافه کن.  
**۳.** پیش‌نمایش را ببین؛ سپس **خروجی و انتشار** را بزن.  
**۴.** پس از رندر، پیوی یا کانال متصل را انتخاب و پست را مرور و منتشر کن.

برای کانال، ابتدا ربات را ادمین کن و کانال را از بخش اتصالات به رسا وصل کن.

### برای توسعه‌دهنده

```bash
git clone https://github.com/imgutss/RasaRichBot.git
cd RasaRichBot
npm run check
npm test
```

به Node.js 20 یا بالاتر نیاز است. برای استقرار مستقل، تنظیمات Worker، بایندینگ‌ها، سکرت‌ها و وبهوک را بر اساس [راهنمای استقرار](docs/DEPLOYMENT.md) بررسی کن؛ اجرای تست‌ها به معنی تضمین عملکرد همهٔ سناریوهای زنده نیست.

### 📁 ساختار پروژه

```text
RasaRichBot/
├── miniapp/       رابط مینی‌اپ و ابزارهای اصلی رسا
├── worker/        ورکر، مسیرها و ماژول‌های ربات
├── tests/         مجموعهٔ تست‌ها
├── docs/          راهنماها و مستندات
├── tools/         ابزارهای توسعه و بررسی
└── patch/         اسکریپت‌های توسعه و تغییرات
```

<br />

## ❔ چند سؤال کوتاه

**آیا بدون کدنویسی می‌شود پست ساخت؟** بله؛ مسیر اصلی با بلوک‌ها و پیش‌نمایش کار می‌کند. HTML و کد برای کار پیشرفته اختیاری‌اند.

**چرا انتشار کانال انجام نمی‌شود؟** اتصال کانال، ادمین‌بودن ربات و مجوز ارسال آن و همچنین دسترسی خودت را بررسی کن؛ متن خطای انتشار هم راهنمای تشخیص است.

**آیا QR و بریل قابل استفاده‌اند؟** ابزار ساخت QR و بیلبورد بریل در استودیو قرار دارد؛ نتیجه را پیش از انتشار و در کلاینت مقصد بررسی کن.

**آیا همهٔ قابلیت‌ها در همهٔ نسخه‌های تلگرام یکسان‌اند؟** نه؛ نتیجهٔ بعضی قالب‌ها، رسانه‌ها و تعامل‌ها به نسخهٔ کلاینت و پشتیبانی Bot API بستگی دارد.

<br />

<a name="docs"></a>
## 📚 بیشتر بخوان

[معماری](docs/ARCHITECTURE.md) · [استقرار](docs/DEPLOYMENT.md) · [مینی‌اپ](docs/MINIAPP.md) · [دکمه‌های ریچ](docs/RICH_BUTTONS.md) · [نسخهٔ اختصاصی](docs/self-install.md) · [اتصال MCP](docs/mcp-connect.md) · [تاریخ تغییرات](CHANGELOG.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md)

<sub>مستندات جزئی و [README نسخهٔ پیشین](https://github.com/imgutss/RasaRichBot/blob/08e2223cd3c76d204b305f668a5b037926f16ca7/README.md) ممکن است رفتار یا تنظیمات قدیمی را شرح دهند؛ برای وضعیت فعلی به یادداشت‌های بالا توجه کن.</sub>

<br />

<div align="center">

**رِسا** &nbsp; · &nbsp; برای ایده‌هایی که می‌خواهند دیده شوند

<sub>Built for Persian creators on Telegram &nbsp; ✦ &nbsp; [MIT License](LICENSE)</sub>

</div>
