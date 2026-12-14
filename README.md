# PacketX — Network Protocol Explorer

**An interactive platform for learning network protocols and visualizing packet flows.**

[فارسی](#فارسی) · [English](#english)

- **Live demo:** [PacketX](https://mruncox.github.io/PacketX/)
- **Original project:** [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/)
- **Original creator:** [Dilum Sanjaya](https://github.com/dilums) · [Website](https://dilum.dev/)

---

<a id="فارسی"></a>
## فارسی

### معرفی

**PacketX** نسخه‌ای فارسی‌سازی‌شده و بازطراحی‌شده از پروژه **Protocol Explorer** است؛ یک محیط تعاملی برای یادگیری پروتکل‌های شبکه، مشاهده مسیر انتقال بسته‌ها و بررسی ساختار ارتباطات اینترنتی.

پروژه اصلی توسط **Dilum Sanjaya** ایجاد و توسعه داده شده است. در این نسخه، **میثاق موسویان (Misaq Mousavian)** مسئول ترجمه فارسی، بومی‌سازی محتوای آموزشی و بازطراحی رابط کاربری بوده است.

> **انتساب و حقوق پروژه:** اعتبار ایده، پروژه اصلی و کار بنیادی Protocol Explorer متعلق به سازنده اصلی، Dilum Sanjaya، است. مشارکت Misaq Mousavian در این نسخه شامل ترجمه فارسی، بومی‌سازی و بازطراحی رابط کاربری است. این مخزن ادعای مالکیت بر پروژه اصلی یا آثار سازنده آن ندارد.

### امکانات

- کاوش و آموزش تعاملی پروتکل‌های شبکه
- شبیه‌سازی ارتباطات TCP و UDP
- نمایش تعاملی توپولوژی شبکه و مسیر حرکت بسته‌ها
- بررسی جزئیات بسته‌ها با Packet Inspector و نمایش داده‌های سطح بایت
- جدول جریان بسته‌ها (Packet Flow Table)
- کنترل مرحله‌ای شبیه‌سازی
- نمایش اطلاعات فنی و ساختار لایه‌های شبکه
- نمایش حالت تاریک و روشن
- رابط واکنش‌گرا برای اندازه‌های مختلف صفحه
- پشتیبانی از چیدمان راست‌به‌چپ (RTL) و چپ‌به‌راست (LTR)
- رابط چندزبانه با پشتیبانی از ۱۵ زبان

### پروتکل‌های تحت پوشش

- **لایه کاربرد:** HTTP/1.1، HTTPS، HTTP/2، HTTP/3 (QUIC)، WebSocket، MQTT، Server-Sent Events (SSE)، HTTP Chunked Transfer، gRPC، DNS، DHCP، SMTP، POP3، IMAP، FTP و SSH
- **لایه انتقال:** TCP، UDP و TLS 1.3
- **لایه شبکه:** IPv4، ICMP و ARP

### زبان‌ها

فارسی، انگلیسی، اسپانیایی، پرتغالی برزیلی، فرانسوی، آلمانی، ترکی، اندونزیایی، ژاپنی، چینی ساده‌شده، چینی سنتی، کره‌ای، هندی، عربی و عبری.

### اجرا به‌صورت محلی

**ویندوز:** فایل `start.bat` را اجرا کنید یا در ترمینال بنویسید:

```bat
start.bat
```

**سایر سیستم‌عامل‌ها (با Python):**

```bash
python serve.py
```

یا از سرور ساده Python استفاده کنید:

```bash
python -m http.server 8000
```

سپس نشانی `http://localhost:8000` را در مرورگر باز کنید.

### اعتبار و ارتباط

- **سازنده اصلی پروژه:** [Dilum Sanjaya](https://github.com/dilums) · [وب‌سایت](https://dilum.dev/)
- **پروژه اصلی:** [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/)
- **مترجم فارسی، مسئول بومی‌سازی و طراح مجدد رابط کاربری این نسخه:** میثاق موسویان (Misaq Mousavian)
- **ایتا:** [pars_pardazan](https://eitaa.com/pars_pardazan)
- **تلگرام:** [pars_pardazan](https://t.me/pars_pardazan)

---

<a id="english"></a>
## English

### About

**PacketX** is a Persian-localized and redesigned edition of **Protocol Explorer**, an interactive environment for learning network protocols, visualizing packet journeys, and exploring how internet communication works.

The original project was created and developed by **Dilum Sanjaya**. In this edition, **Misaq Mousavian** is responsible for the Persian translation, educational content localization, and UI redesign.

> **Attribution and ownership:** The original concept, Protocol Explorer project, and its foundational work are credited to its original creator, Dilum Sanjaya. Misaq Mousavian's contributions to this edition are Persian translation, localization, and UI redesign. This repository does not claim ownership of the original project or its creator's work.

### Features

- Interactive network protocol exploration and learning
- TCP and UDP communication simulations
- Interactive network topology and packet-route visualization
- Packet Inspector with byte-level packet details
- Packet Flow Table
- Step-by-step simulation controls
- Protocol details and network-layer information
- Dark and Light themes
- Responsive layouts for different screen sizes
- Right-to-left (RTL) and left-to-right (LTR) layout support
- Multilingual interface supporting 15 languages

### Protocol Coverage

- **Application layer:** HTTP/1.1, HTTPS, HTTP/2, HTTP/3 (QUIC), WebSocket, MQTT, Server-Sent Events (SSE), HTTP Chunked Transfer, gRPC, DNS, DHCP, SMTP, POP3, IMAP, FTP, and SSH
- **Transport layer:** TCP, UDP, and TLS 1.3
- **Network layer:** IPv4, ICMP, and ARP

### Languages

Persian, English, Spanish, Brazilian Portuguese, French, German, Turkish, Indonesian, Japanese, Simplified Chinese, Traditional Chinese, Korean, Hindi, Arabic, and Hebrew.

### Run Locally

**Windows:** Run `start.bat`, or execute:

```bat
start.bat
```

**Other operating systems (Python):**

```bash
python serve.py
```

Alternatively, use Python's built-in HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

### Credits and Contact

- **Original creator:** [Dilum Sanjaya](https://github.com/dilums) · [Website](https://dilum.dev/)
- **Original project:** [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/)
- **Persian translator, localization lead, and UI redesign for this edition:** Misaq Mousavian (میثاق موسویان)
- **Eitaa:** [pars_pardazan](https://eitaa.com/pars_pardazan)
- **Telegram:** [pars_pardazan](https://t.me/pars_pardazan)

---

Special thanks to Dilum Sanjaya for creating the original Protocol Explorer and to everyone who supports accessible, interactive technical education.
