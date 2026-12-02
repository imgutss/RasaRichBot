<div align="center">

<img src="docs/assets/rasa-hero.jpg" alt="Rasa — Rich Post Studio. Create, preview, publish." width="100%" />

<br />

### از یک ایده تا یک پستِ ماندگار

استودیوی فارسیِ ساخت و انتشار پیام‌های ریچ تلگرام؛<br />
**بلوک‌ها را بچین، زنده ببین، با خیال راحت منتشر کن.**

[![Open Bot](https://img.shields.io/badge/OPEN%20BOT-%40RasaRichBot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/RasaRichBot)
[![Mini App](https://img.shields.io/badge/MINI%20APP-OPEN%20STUDIO-36DDBB?style=for-the-badge&logo=telegram&logoColor=07151A)](https://rich-post-bot.4lisarani-1.workers.dev/app)

<sub>TELEGRAM MINI APP &nbsp; ✦ &nbsp; CLOUDFLARE WORKERS &nbsp; ✦ &nbsp; PERSIAN FIRST</sub>

</div>

<br />

## ✦ یک استودیو، تمام مسیر

| 🧱 ساخت | 👁 پیش‌نمایش |
|:---|:---|
| ویرایش بلوکی، متن و عنوان، جدول، نقل‌قول، فرمول، رسانه و دکمه‌های ریچ. | پیش‌نمایش زندهٔ هر بخش و نمای موبایل / دسکتاپ برای دیدن ترکیب پست. |
| **✨ استودیوی ریچ** | **📤 انتشار مرحله‌ای** |
| ابزارهای متن و بریل، QR، محتوای گرافیکی، دکمه‌ها و خروجی HTML در کنار بوم. | رندر نهایی ← انتخاب پیوی یا کانال متصل ← بررسی ← انتشار با ربات رسا. |
| **🗂 ابزارهای رسا** | **⚡ فراتر از ویرایش** |
| پیش‌نویس، قالب، برند، اتصال کانال و زمان‌بندی در منوی اصلی. | هوش مصنوعی، ابزارهای تعاملی، مینی‌گیم دوز و خروجی کد پیشرفته. |

> **وضعیت قابلیت‌ها:** اموجی پرمیوم فعلاً قفل است. زمان‌بندی در منوی رسا قرار دارد؛ تقویم داخلی استودیوی ریچ صرفاً محلی است و خودش انتشار خودکار انجام نمی‌دهد. بازی دوز پس از انتشار نیاز به تعامل تلگرام دارد؛ رفتار دکمه‌ها در همهٔ کلاینت‌ها تأیید نشده است.

<br />

## ◇ معماری رِسا

یک ورکر، چند شاخه: مینی‌اپ و ربات از یک لایهٔ مشترک استفاده می‌کنند؛ داده‌ها و رویدادها مسیر خودشان را دارند.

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

<sub>مسیر انتشار مینی‌اپ پس از احراز هویت، دسترسی مقصد را بررسی می‌کند؛ فایل‌های محلی پیش از انتشار آماده و آپلود می‌شوند.</sub>

<br />

## ↗ شروع

**کاربر:** [ربات رسا](https://t.me/RasaRichBot) را باز کن، وارد مینی‌اپ شو و از بخش **ساخت** شروع کن. برای انتشار در کانال، ربات را ادمین کن و کانال را به رسا وصل کن.

**توسعه‌دهنده:** کد ورکر در [`worker/`](worker/) و رابط در [`miniapp/`](miniapp/) قرار دارد. برای بررسی محلی با Node.js 20 یا بالاتر:

```bash
npm run check
npm test
```

[راهنمای استقرار](docs/DEPLOYMENT.md) · [مستندات معماری](docs/ARCHITECTURE.md) · [نسخهٔ اختصاصی](docs/self-install.md) · [تغییرات](CHANGELOG.md) · [گزارش امنیتی](SECURITY.md)

<sub>بعضی مستندات جزئی ممکن است مربوط به نسخه‌های پیشین باشند. توکن‌ها و کلیدهای واقعی را هرگز در مخزن قرار ندهید.</sub>

<br />

<div align="center">

**رِسا** &nbsp; · &nbsp; برای ایده‌هایی که می‌خواهند دیده شوند

<sub>ساخته‌شده با دقت، برای فارسی و تلگرام &nbsp; ✦ &nbsp; [MIT License](LICENSE)</sub>

</div>
