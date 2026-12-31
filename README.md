<div align="center">

<a href="./README.md"><img alt="English (current)" src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-Current-26A5E4?style=for-the-badge" /></a>
<a href="./README.fa.md"><img alt="فارسی" src="https://img.shields.io/badge/%F0%9F%87%AE%F0%9F%87%B7%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-View-6e7781?style=for-the-badge" /></a>

</div>

<div align="center">

<img src="assets/banner.jpg" alt="Folio PDF Bot banner" width="640" />

<br/>

<img src="assets/logo.png" alt="Folio logo" width="110" />

# Folio PDF Bot

**Scan · Edit · Protect · AI**

**Persian Telegram PDF Bot** for PDF editing, scanning, format conversion, OCR, and AI document tools, built with Go, with an official Telegram Mini App for a modern dashboard experience.

<p>
  <img alt="Go" src="https://img.shields.io/badge/Go-1.21%2B-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img alt="Telegram Bot" src="https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img alt="Telegram Mini App" src="https://img.shields.io/badge/Telegram-Mini%20App-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img alt="Persian RTL" src="https://img.shields.io/badge/Persian-RTL-7B4AE2?style=for-the-badge" />
  <img alt="WeasyPrint 65.1" src="https://img.shields.io/badge/WeasyPrint-65.1-FF6B6B?style=for-the-badge" />
  <img alt="OCR Tesseract" src="https://img.shields.io/badge/OCR-Tesseract%20fas%20%2B%20eng-4B8BBE?style=for-the-badge" />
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

## Direct Telegram Links

| | |
|---|---|
| **Telegram Bot** | [https://t.me/FolioPDF_bot](https://t.me/FolioPDF_bot) |
| **Official News Channel** | [https://t.me/FolioPDF](https://t.me/FolioPDF) |

Open [@FolioPDF_bot](https://t.me/FolioPDF_bot) in Telegram and send `/start` to get the main menu in seconds.

---

## Official Telegram Mini App

<p align="center">
  <img src="assets/folio-miniapp-banner.webp" alt="Folio Mini App is now live on Telegram" width="720" />
</p>

Folio now ships with an **official Telegram Mini App**: a dark, glassmorphic Persian RTL interface in obsidian, gold, and icy teal tones, styled with the Vazirmatn typeface and opened right inside Telegram from [@FolioPDF_bot](https://t.me/FolioPDF_bot).

- **Categorized tools at a glance:** a searchable tool library split into Free, VIP, and Coming Soon sections, with one-tap deep links that open the chosen tool in the bot chat.
- **Live referral leaderboard:** the top inviters of the week shown live, with your own invite progress and a one-tap copy button for your personal invite link.
- **Personal user dashboard:** your real plan and VIP days left, today's quota usage, files processed, AI requests today, and referral progress, all read live from the bot database.
- **Secure Owner Admin Console:** a read-only admin space with five sections (`Overview · Users · Tools · AI · Referrals & Support`) showing live user counts, the searchable users list, tool analytics, AI usage by provider, top inviters, and the latest support messages.
- **Telegram-native security:** every personal request is verified with Telegram `initData` using HMAC-SHA256, a 24-hour freshness check, and constant-time comparison. Non-admin users get a 403 on admin endpoints, and the public leaderboard only exposes masked display names.

---

## What is Folio? (Persian Telegram PDF Bot)

**Folio** is an all-in-one **Persian Telegram PDF bot** for PDF editing, document scanning, format conversion, OCR, and AI-powered document workflows. It is engineered in Go for fast concurrent handling, so multiple users can scan, merge, convert, and process files at the same time without waiting in line.

From turning phone photos into clean PDFs and converting an **HTML slide deck to a 16:9 landscape PDF** to creating **PDF to Word with Persian RTL/bidi** layout, voice transcription, translation, and summarization, Folio brings a complete document toolbox into a single Telegram chat. The interface speaks Persian and English, with Persian typography out of the box, and the **Telegram Mini App** gives it a modern glassmorphic dashboard.

### Built for Persian documents and students

- **Persian first:** Vazirmatn typography, right-to-left layout support, and smart Persian RTL/bidi cleanup in Word exports.
- **Presentation ready:** automatic **16:9 landscape multi-slide mode** for HTML slide decks, one slide per page, beside a clean **A4 portrait article mode** for regular pages.
- **Exam-night toolkit:** scan notes, merge and split chapters, compress files for Telegram, add covers, watermarks, and page numbers, then transcribe voice notes to text and summarize or translate your PDFs.
- **Free everyday PDF tools:** 17 daily PDF tools are free. Five Pro tools (OCR, PDF to Word, PDF/A, Compare, Redact) are part of VIP, and you can earn free VIP days through referrals.
- **Calm chat experience:** a single-active-menu layout keeps exactly one glass menu at the bottom of the chat, and direct support reaches the admin team in one tap.

---

## Latest Engine Upgrades

### Chat UX: Single Active Menu

No more stacked, duplicated menus in the chat. Folio now keeps **exactly one active glass inline menu** at the bottom of the conversation:

- Opening `/start` or tapping Home replaces the previous menu instead of piling up new ones.
- Closing a tool or a menu removes the old message and sends one fresh main menu, so the chat never ends up with zero or several menus.
- All message cleanups are fail-open: if Telegram refuses to delete an old message, your workflow carries on untouched.

### Automatic VIP Activation Notifications

Every route to VIP now sends a warm, tailored activation message the moment it succeeds:

- Redeeming a VIP code
- Earning a referral reward
- An admin grant or extension from the panel

### 12 Upcoming Student Features (including Image Translation)

The "Coming Soon" area in both the bot and the Mini App previews the next wave of student-focused tools, ready to be switched on one by one:

1. **Student Handout Maker:** 2 or 4 pages per A4 sheet with an automatic student cover page
2. **CamScanner-Style Scan Filters:** auto-deskew, shadow removal, magic color, black and white, and sharpen enhancements
3. **Chat with PDF:** ask questions about the content of a document
4. **Exam Flashcards:** study cards generated from notes and PDFs
5. **PDF to Voice:** turn notes and books into natural Persian audio
6. **Plain Text to PDF:** a clean Persian-typography PDF from a simple text message
7. **Ready-Made Templates:** resume, university project cover, and common form templates
8. **Practice Quiz from Notes:** auto-generated multiple-choice and short-answer questions
9. **Exam-Night Summary:** key definitions, formulas, and notes on a single page
10. **Slides to Handout:** a readable, printable handout from PowerPoint slides
11. **Image Translation (ترجمه از روی عکس):** send a photo of notes, a book page, or an exercise and get the text translated into Persian or English on the spot
12. **Text to Excel Table (متن به جدول اکسل):** turn text into a structured Excel table.

### HTML Slide Deck to 16:9 PDF (WeasyPrint 65.1)

Folio's HTML to PDF converter now runs on **WeasyPrint 65.1** with the **Vazirmatn** Persian font stack, replacing weak browser-less rendering with true paged CSS output.

- **Smart slide-deck detection:** any HTML presentation with at least two slides (class-based decks or Reveal.js structure) is detected automatically and printed as one **16:9 landscape page per slide** (1280 x 720 equivalent).
- **Every slide included:** inactive and hidden slides are shown in print, and JavaScript navigation controls are removed automatically.
- **A4 portrait article mode:** regular HTML pages and long articles keep a clean, readable A4 portrait layout with lowest-priority print defaults, so the page's own CSS always wins.
- **Safe and resilient:** HTML and CSS are sanitized (no local file reads, no SSRF fetches, safe data URI media only), with LibreOffice and wkhtmltopdf fallbacks if WeasyPrint is unavailable.

### PDF to Word with Persian RTL/bidi

The Pro **PDF to Word** tool produces editable Word documents from PDFs (VIP), and it now ships the full Persian pipeline:

- **Clean Unicode:** Arabic presentation forms are normalized back to standard Unicode letters, including Arabic kaf and yeh variants.
- **True right-to-left layout:** Persian paragraphs are marked bidi and right-aligned, Persian runs get RTL direction with the Vazirmatn complex-script font, and Persian tables are marked right-to-left.
- **English untouched:** Latin and LTR content stays exactly as it was. Post-processing is fail-open and atomic, so the original Word output is never corrupted.
- **Image-heavy guard:** PDFs with more than 250 embedded images skip the heavy conversion engine and get a clean, text-based Persian Word file in a fraction of a second, with no memory crash. Scanned PDFs with no text layer are redirected to OCR with a clear note.

### Direct Support, Referral Leaderboard & Forwardable Banner

- **Direct Support:** choose `💬 پیام به ادمین` in the main menu to send a text, photo, or file straight to the admin team, with a direct reply thread and a support inbox in the admin panel.
- **Referral Leaderboard:** the public `/top` command shows the top 5 inviters with privacy-safe masked names, and the Mini App shows the live leaderboard too.
- **Free VIP Rewards:** earn free VIP days with qualified invites (3 qualified invites currently unlock 6 days of VIP, configurable by the admin), with warm automatic VIP activation notifications.
- **Forwardable Referral Banner:** a one-tap shareable banner makes inviting friends even easier.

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
| **PDF to Word** | Editable Word documents from PDFs (VIP), with full Persian RTL/bidi post-processing and a fast text fallback for image-heavy PDFs |
| **PDF to Images** | Every page rendered to PNG and delivered in a ZIP |
| **Extract Images to ZIP** | Pull out all embedded images from a PDF in one archive |
| **HTML / URL to PDF** | Convert an HTML file or a public web page to PDF with WeasyPrint 65.1 and Vazirmatn in A4 portrait article mode, with full SSRF protection |
| **HTML Slide Deck to 16:9 PDF** | Automatic multi-slide presentation mode: one full-bleed 16:9 landscape page per slide, inactive slides included, controls removed |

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

### Telegram Mini App

| Feature | Details |
|---|---|
| **Dark Glassmorphic UI** | Persian RTL interface in obsidian, gold, and icy teal tones with Vazirmatn typography and lucide icons |
| **Categorized Tool Library** | Search and filter Free, VIP, and Coming Soon tools, with deep links that open each tool in the bot |
| **Live Referral Leaderboard** | Top inviters shown live, plus your own invite progress and a copy button for your invite link |
| **Personal Dashboard** | Real plan and VIP days left, quota usage today, files processed, AI requests today, and referral progress |
| **Owner Admin Console** | Five read-only sections: Overview, Users, Tools, AI, and Referrals & Support |
| **Verified Sign-In** | Telegram `initData` HMAC-SHA256 validation with a 24-hour freshness window and admin-only access checks |

### Admin, Support & Monetization

| Feature | Details |
|---|---|
| **SQLite-Backed `/admin` Panel** | Dynamic admins, VIP with timed expiration, VIP users list, force-join channel check, daily quota, feature flags with Live / Coming Soon / Disabled states, broadcast, user lookup by `@username` or forwarded message, CSV export, and SQLite backup |
| **AI Usage & Token Dashboard** | Today, last 7 days, and all-time tabs with real token counts where the provider reports them, honest estimates otherwise, plus 80% threshold and `429` alerts |
| **Direct Support Inbox** | User messages to admins (`💬 پیام به ادمین`) with text, photo, and file support, direct admin reply, and a support inbox in the panel |
| **VIP Activation Codes** | Redeemable codes to activate VIP access with warm activation notifications |
| **Auto VIP Notifications** | A tailored activation message for code redemption, referral rewards, and admin grants |
| **Referral Rewards & Leaderboard** | Qualified invites unlock free VIP days (3 invites = 6 days in the current setup, configurable by the admin), public `/top` leaderboard, and a forwardable referral banner |
| **Tool Usage Analytics** | Admin insights into which tools users use most, with today, 7-day, and all-time totals |
| **Single Active Menu** | Always exactly one fresh glass inline menu at the bottom of the chat |

---

## High-Level Architecture

```mermaid
flowchart LR
    U["Telegram User"] --> TG["Telegram Bot API"]
    U --> MA["Telegram Mini App<br/>React + Vite, RTL"]
    MA --> API["Mini App API<br/>HMAC initData"]
    TG --> B["Folio Bot<br/>Go + telebot.v3"]
    API --> B
    B --> PDF["PDF & Scanning Engine<br/>pdfcpu, Poppler, Ghostscript"]
    B --> OFF["Office, OCR & HTML Tools<br/>LibreOffice, Tesseract, FFmpeg, WeasyPrint 65.1"]
    B --> AI["AI & Voice Suite<br/>Multi-provider fallback chain"]
    B --> DB[("SQLite<br/>users, settings, quotas")]
    B --> ADM["Admin Panel & Mini App Console<br/>feature flags, support inbox, stats"]
    AI --> G["Gemini API"]
    AI --> OR["OpenRouter"]
    AI --> CF["Cloudflare Workers AI<br/>Whisper + Llama"]
    PDF --> OUT["Finished PDF / DOCX / ZIP / TXT"]
    OFF --> OUT
    AI --> OUT
    OUT --> TG
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Go (`telebot.v3`, `pdfcpu`) |
| **Mini App** | React 18, TypeScript, Vite 5, lucide icons, Telegram WebApp SDK |
| **Mini App Hosting** | Vercel |
| **Database** | SQLite (`modernc.org/sqlite`, pure Go) |
| **Document Parsing** | Pure-Go `.docx` parser and persistent DOCX XML post-processing |
| **HTML to PDF** | WeasyPrint 65.1 (Pango + HarfBuzz) with LibreOffice and wkhtmltopdf fallbacks |
| **Persian Typography** | Vazirmatn font stack (Regular, Medium, Bold) |
| **Containerization** | Docker |
| **Office Conversion** | LibreOffice (headless) |
| **PDF Rendering & Text** | Poppler |
| **PDF Archival** | Ghostscript |
| **OCR** | Tesseract OCR (`fas` / `eng`) |
| **Media Processing** | FFmpeg |
| **AI Providers** | Gemini API, OpenRouter, Cloudflare Workers AI (Whisper + Llama) |
| **Bot Deployment** | Her own server |

---

## Roadmap (Coming Soon)

- **Student Handout Maker:** 2 or 4 pages per A4 sheet with an automatic student cover page
- **CamScanner-Style Scan Filters:** auto-deskew, shadow removal, magic color, black and white, and sharpen enhancements
- **Chat with PDF:** ask questions about the content of a document
- **Exam Flashcards:** study cards generated from notes and PDFs
- **PDF to Voice:** turn notes and books into natural Persian audio
- **Plain Text to PDF:** a clean Persian-typography PDF from a simple text message
- **Ready-Made Templates:** resume, university project cover, and common form templates
- **Practice Quiz from Notes:** auto-generated multiple-choice and short-answer questions
- **Exam-Night Summary:** key definitions, formulas, and notes on a single page
- **Slides to Handout:** a readable, printable handout from PowerPoint slides
- **Image Translation (ترجمه از روی عکس):** translate the text in a photo of notes, a book page, or an exercise into Persian or English
- **Text to Excel Table (متن به جدول اکسل):** turn text into a structured Excel table.

---

## FAQ

### Does Folio have a Telegram Mini App?

Yes. [@FolioPDF_bot](https://t.me/FolioPDF_bot) comes with an official **Telegram Mini App** in a dark glassmorphic Persian RTL design. It includes a searchable categorized tool library, a live referral leaderboard, a personal dashboard with your real plan, VIP days left, daily usage and AI requests today, and a secure Owner Admin Console with five read-only sections: Overview, Users, Tools, AI, and Referrals & Support.

### What is the best Persian Telegram PDF bot?

[Folio (@FolioPDF_bot)](https://t.me/FolioPDF_bot) is a Persian Telegram PDF bot with free everyday tools for editing, scanning, merging, compressing, and converting PDFs, plus Persian typography, right-to-left Word export, OCR, and AI study tools. It runs fast concurrent processing in Go and opens directly in Telegram with no installation.

### How do I convert an HTML slide deck to a 16:9 PDF in Telegram?

Send the HTML file (or a public link) to [@FolioPDF_bot](https://t.me/FolioPDF_bot) and choose `HTML / URL to PDF`. Folio detects when the page contains two or more slides (class-based decks or Reveal.js) and renders each slide as its own **16:9 landscape page** using WeasyPrint 65.1 and the Vazirmatn font. Regular articles stay in clean A4 portrait mode.

### How do I convert a Persian PDF to an editable Word document with RTL layout?

Use the `PDF to Word` tool (VIP). The **PDF to Word with Persian RTL/bidi** post-processing converts Arabic presentation forms to standard Unicode, marks Persian paragraphs as bidi and right-to-left, applies RTL runs with the Vazirmatn font, makes Persian tables right-to-left, and leaves English content untouched. PDFs with more than 250 embedded images automatically get a clean, text-based Persian Word file as a fast fallback, and scanned PDFs without a text layer are guided to OCR.

### Is there free OCR for Persian and English?

Folio includes Persian and English OCR powered by Tesseract (`fas` + `eng`) that produces searchable PDFs and extracted text. OCR is one of the five Pro (VIP) tools; you can unlock VIP for free by inviting 3 qualified friends (currently 6 days of VIP) or by redeeming a VIP code.

### How do I merge, split, or compress PDFs on Telegram for free?

Folio's everyday tools are free: merge PDFs, split or extract pages, delete, reorder, rotate, compress, add watermarks and page numbers, sign with an image stamp, protect or unlock, scan photos to PDF, and repair damaged files. There is a fair daily quota for free users, while VIP removes the daily quota and the small footer on output pages.

### How does the referral leaderboard work?

The public `/top` command shows the top 5 inviters with privacy-safe masked names, and the Mini App shows the live leaderboard too. Qualified invites earn free VIP days with automatic activation notifications (3 qualified invites currently unlock 6 days of VIP, configurable by the admin). Your personal invite link and a forwardable banner live in the VIP menu and the Mini App.

### What is Folio's exam-night student toolkit?

Folio is made for students rushing an exam: scan handwritten or printed notes into clean PDFs, merge lecture files, split and extract chapters, compress files for Telegram sharing, add a cover and page numbers, convert Office and HTML slides to PDF, transcribe voice notes to text, summarize long PDFs, and translate study material. Student tools on the roadmap include a handout maker, exam flashcards, PDF to voice, practice quizzes, an exam-night summary, and image translation.

---

## About the Author

Built and maintained by **Fateme Hamdavi**, Computer Science student at Malayer University · GitHub: [@FatemeHamdavi2001](https://github.com/FatemeHamdavi2001)

---

> **Note:** Source code is kept private. This repository serves as the public showcase and documentation for [@FolioPDF_bot](https://t.me/FolioPDF_bot).
