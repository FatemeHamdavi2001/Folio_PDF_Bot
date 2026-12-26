<div align="center">

<img src="assets/banner.jpg" alt="Folio PDF Bot banner" width="640" />

<br/>

<img src="assets/logo.png" alt="Folio logo" width="110" />

# Folio PDF Bot

**Scan · Edit · Protect · AI**

An all-in-one Telegram PDF, scanning, format conversion, and AI document assistant built with Go.

<p>
  <img alt="Go" src="https://img.shields.io/badge/Go-1.21%2B-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img alt="Telegram Bot" src="https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Embedded-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img alt="Private Source" src="https://img.shields.io/badge/Source-Private-6e7781?style=for-the-badge&logo=github&logoColor=white" />
</p>

<a href="https://t.me/FolioPDF_bot">
  <img alt="Try Folio on Telegram" src="https://img.shields.io/badge/Telegram-Open%20@FolioPDF__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
</a>
<a href="https://t.me/FolioPDF">
  <img alt="Folio news channel" src="https://img.shields.io/badge/Channel-@FolioPDF-2AABEE?style=for-the-badge&logo=telegram&logoColor=white" />
</a>

</div>

---

## Try It Live

| | |
|---|---|
| **Telegram Bot** | [@FolioPDF_bot](https://t.me/FolioPDF_bot) |
| **Official News Channel** | [@FolioPDF](https://t.me/FolioPDF) |

---

## What is Folio?

**Folio** is an all-in-one Telegram assistant for PDF editing, document scanning, format conversion, and AI-powered document workflows. It is engineered in Go for fast concurrent handling, so multiple users can scan, merge, convert, and process files at the same time without waiting in line. From turning phone photos into clean PDFs to voice transcription, translation, and summarization, Folio brings a complete document toolbox into a single Telegram chat.

---

## Key Features

### Core PDF & Scanning

| Feature | Details |
|---|---|
| **Info & Rename** | Page count, file size, title, and author at a glance, plus rename and metadata editing |
| **Merge PDFs** | Combine multiple files into one PDF in the order you send them |
| **Split & Extract** | Extract selected pages (for example `1-3,5`) or split every page into its own file in a ZIP |
| **Delete Pages** | Remove specific pages with flexible page ranges |
| **Reorder & Reverse** | Custom page order (for example `3,1,2,4`) or reverse the entire document |
| **Rotate** | Rotate all pages or selected pages by 90, 180, or 270 degrees |
| **Compress** | Optimize PDFs and see how much space you saved |
| **Watermark & Page Numbers** | Custom text watermark with angle and opacity, plus page numbers on every page |
| **Image Stamp & Signature** | Add a PNG or JPG signature to all, first, last, or selected pages at a chosen corner or center |
| **Auto-Sized Covers** | Cover pages generated to match the exact dimensions of the first page, with no stretching |
| **Protect & Unlock** | AES-256 password protection and unlocking of password-protected PDFs |
| **Scan Images to PDF** | Send photos, apply a filter (original, magic, black & white, grayscale, contrast), pick page size and rotation, then build a PDF |
| **Repair & Optimize** | Structural health check and a clean, optimized copy of damaged files |
| **Clickable Bot Footer Branding** | A small clickable `t.me/FolioPDF_bot` footer on output pages, removed for VIP users |

### Format Conversion

| Feature | Details |
|---|---|
| **Office to PDF** | Word, PowerPoint, Excel, ODT/ODP/ODS, RTF, and TXT to PDF via headless LibreOffice |
| **PDF to Word** | Editable Word documents from PDFs (VIP) |
| **PDF to Images** | Every page rendered to PNG and delivered in a ZIP |
| **Extract Images to ZIP** | Pull out all embedded images from a PDF in one archive |
| **HTML / URL to PDF** | Convert an HTML file or a public web page to PDF, with full SSRF protection |

### Pro Tools

| Feature | Details |
|---|---|
| **Crop Margins** | Trim margins from all four sides by percentage or custom value |
| **Persian / English OCR** | Searchable PDFs with Tesseract (`fas` + `eng`) or OCRmyPDF, plus the extracted text (VIP) |
| **PDF/A Archival** | Standard PDF/A-2b output for long-term archiving (VIP) |
| **Compare Two PDFs** | Page count, size, metadata, and visual page differences with a difference image pack (VIP) |
| **Redact Sensitive Content** | Black out headers, footers, the center, or a custom area, irreversibly when rendered (VIP) |

### AI & Voice Suite

| Feature | Details |
|---|---|
| **Voice & Video to Text** | Transcribe voice messages, audio files, video, and video notes. Long audio is split automatically and delivered as a UTF-8 `.txt` file (with BOM) for clean Persian output |
| **Smart Summarization** | Short, key-point summaries from text messages, `.txt` files, PDFs, or Word `.docx` documents |
| **Smart Translation** | Translate text, `.txt`, PDF, or Word `.docx` content into Persian, English, Arabic, German, French, or Turkish |
| **Configurable Audio Language** | Per-user default audio language stored in SQLite (auto-detect or a chosen language) |
| **Resilient Multi-Provider Chain** | Automatic multi-key rotation and a silent HTTP `429` fallback chain across Gemini, OpenRouter, and Cloudflare Workers AI (Whisper + Llama) |

### Admin & Monetization

| Feature | Details |
|---|---|
| **SQLite-Backed `/admin` Panel** | Dynamic admins, VIP with timed expiration, force-join channel check, daily quota, feature flags with Live / Coming Soon / Disabled states, broadcast, user lookup by `@username` or forwarded message, CSV export, and SQLite backup |
| **Daily UTC AI Usage Dashboard** | Tracks daily AI usage with 80% threshold and `429` alerts |
| **VIP Activation Codes** | Redeemable codes to activate VIP access |
| **Referral Rewards** | 3 qualified invites reward the user with 3 days of VIP |

---

## High-Level Architecture

```mermaid
flowchart LR
    U["Telegram User"] --> TG["Telegram Bot API"]
    TG --> B["Folio Bot<br/>Go + telebot.v3"]
    B --> PDF["PDF & Scanning Engine<br/>pdfcpu, Poppler, Ghostscript"]
    B --> OFF["Office & OCR Tools<br/>LibreOffice, Tesseract, FFmpeg"]
    B --> AI["AI & Voice Suite<br/>Multi-provider fallback chain"]
    B --> DB[("SQLite<br/>users, settings, quotas")]
    B --> ADM["Admin Panel<br/>feature flags, stats, broadcasts"]
    AI --> G["Gemini API"]
    AI --> OR["OpenRouter"]
    AI --> CF["Cloudflare Workers AI<br/>Whisper + Llama"]
    PDF --> OUT["Finished PDF / ZIP / TXT"]
    OFF --> OUT
    AI --> OUT
    OUT --> TG
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Go (`telebot.v3`, `pdfcpu`) |
| **Database** | SQLite (`modernc.org/sqlite`, pure Go) |
| **Document Parsing** | Pure-Go `.docx` parser |
| **Containerization** | Docker |
| **Office Conversion** | LibreOffice (headless) |
| **PDF Rendering & Text** | Poppler |
| **PDF Archival** | Ghostscript |
| **OCR** | Tesseract OCR (`fas` / `eng`) |
| **Media Processing** | FFmpeg |
| **AI Providers** | Gemini API, OpenRouter, Cloudflare Workers AI (Whisper + Llama) |
| **Deployment** | Railway |

---

## Roadmap (Coming Soon)

- **Student Handout Maker**: 2 or 4 pages per sheet with an automatic cover page
- **CamScanner-Style Scan Filters**: magic, black & white, and sharpen enhancements
- **Chat with PDF**: ask questions about the content of a document
- **Flashcards Generator**: study cards built from notes and PDFs

---

## About the Author

Built and maintained by **Fateme Hamdavi**, Computer Science student at Malayer University · GitHub: [@FatemeHamdavi2001](https://github.com/FatemeHamdavi2001)

---

<div dir="rtl">

## نسخه فارسی

**فولیو (Folio)** یک دستیار همه‌کاره تلگرامی برای PDF، اسکن، تبدیل فرمت و کارهای هوش مصنوعی است که با زبان **Go** نوشته شده و برای پردازش سریع و همزمان طراحی شده است. از تبدیل عکس‌های گوشی به PDF تمیز تا تبدیل صوت به متن، خلاصه‌نویسی و ترجمه، همه‌ی ابزارهای یک جعبه‌ابزار کامل اسناد را داخل یک چت تلگرام جمع کرده است.

### امکانات اصلی

- **PDF و اسکن:** اطلاعات و تغییر نام، ادغام، تقسیم و استخراج صفحات، حذف صفحات، مرتب‌سازی و معکوس کردن ترتیب، چرخش، فشرده‌سازی، واترمارک و شماره صفحه، مهر و امضای تصویری، کاورهای هم‌ابعاد با صفحه اول، رمزگذاری و باز کردن قفل، اسکن عکس به PDF با فیلترهای مختلف، تعمیر و بهینه‌سازی، و فوتر کلیک‌خور `t.me/FolioPDF_bot` پایین صفحات که برای کاربران VIP حذف می‌شود.
- **تبدیل فرمت‌ها:** تبدیل آفیس (Word، PowerPoint، Excel) به PDF، PDF به Word (ویژه VIP)، PDF به تصویر، استخراج عکس‌ها در فایل ZIP، و تبدیل HTML یا لینک به PDF.
- **ابزارهای حرفه‌ای:** برش حاشیه، OCR فارسی و انگلیسی (ویژه VIP)، آرشیو PDF/A (ویژه VIP)، مقایسه دو PDF (ویژه VIP)، و سیاه‌کردن بخش‌های محرمانه (ویژه VIP).
- **صوت و هوش مصنوعی:** تبدیل صوت و ویدیو به متن با تحویل خودکار فایل `.txt` با کدگذاری UTF-8 و BOM، خلاصه‌نویسی هوشمند و ترجمه هوشمند از متن، فایل `.txt`، PDF یا Word (`.docx`)، زبان قابل تنظیم برای صوت، و چرخش خودکار چند کلید به همراه سوئیچ بی‌صدا هنگام خطای HTTP `429` بین Gemini، OpenRouter و Cloudflare Workers AI (مدل‌های Whisper و Llama).
- **پنل ادمین و درآمد:** پنل `/admin` مبتنی بر SQLite با ادمین‌های پویا، VIP زمان‌دار، بررسی عضویت اجباری کانال، سهمیه روزانه، Feature Flag ها با سه حالت «فعال / به‌زودی / غیرفعال»، پیام همگانی، جست‌وجوی کاربر با `@username` یا فوروارد، خروجی CSV، بکاپ SQLite و داشبورد روزانه مصرف هوش مصنوعی (به وقت UTC) همراه با هشدار ۸۰٪ و خطاهای `429`؛ کدهای فعال‌سازی VIP و سیستم پاداش دعوت (۳ دعوت موفق = ۳ روز VIP).

### تکنولوژی‌ها

Go (`telebot.v3`، `pdfcpu`) · SQLite (`modernc.org/sqlite`) · Pure-Go `.docx` parser · Docker · LibreOffice · Poppler · Ghostscript · Tesseract OCR (فارسی و انگلیسی) · FFmpeg · Gemini API · OpenRouter · Cloudflare Workers AI · Railway

### لینک‌ها

- **ربات تلگرام:** [@FolioPDF_bot](https://t.me/FolioPDF_bot)
- **کانال رسمی اطلاع‌رسانی:** [@FolioPDF](https://t.me/FolioPDF)

</div>

---

> **Note:** Source code is kept private. This repository serves as the public showcase and documentation for [@FolioPDF_bot](https://t.me/FolioPDF_bot).
