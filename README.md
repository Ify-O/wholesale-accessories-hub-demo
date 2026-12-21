<p align="center">
  <img src="logo.svg" width="140" alt="Wholesale Accessories Hub logo">
</p>

<h1 align="center">Wholesale Accessories Hub</h1>

<p align="center">
  <b>Your trusted wholesale jewelry and accessory supplier.</b><br>
  A fast, secure, mobile-friendly website where retailers browse the catalogue and get in touch.
</p>

<p align="center">
  <a href="https://wholesaleaccessorieshub.netlify.app/"><b>Live site</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

![Homepage](screenshots/home.jpg)

> This is the public overview of the live site. The source code is kept in a private repository.

---

## Overview

Retailers and resellers need a supplier they can trust, with clear products and an easy way to
order. This site presents the catalogue, explains the business, and turns visits into enquiries
through a contact form, WhatsApp and Telegram.

| Status | Hosting | Stack | Backend |
| --- | --- | --- | --- |
| Live | Netlify | HTML, CSS, JavaScript | None (Netlify Forms) |

## Features

**For visitors**

- **Premium look:** ivory, black and champagne gold, elegant serif headings and arch-framed photography.
- **Transparent prices:** prices are exactly as you see, with no hidden prices.
- **Catalogue in four collections:** jewelry sets, earrings, necklaces, and brooches, bangles and more, with an *Enquire on WhatsApp* link on every piece that names it for you.
- **Ordering in five steps:** join the Telegram channel or WhatsApp group, browse and pick, send your list, confirm and pay, receive and sell.
- **Client reviews** that move on their own, with a pause button.
- **Clear story:** About and Team pages explain who the business is and how it works.
- **Easy to reach:** contact form, one-tap WhatsApp chat, WhatsApp group and Telegram channel invitations, social links.
- **Works on every screen:** responsive layout for phones, tablets and desktops.

**Under the hood**

- **Contact form with spam protection:** Netlify Forms, a honeypot field, length limits, and an international phone field that always sends the country code.
- **Security headers:** strict Content Security Policy, HSTS, clickjacking and sniffing protection, set by the host.
- **Pinned outside files:** CDN libraries are allowed by exact folder and version, with integrity hashes.
- **Fast pages:** compressed, lazy-loaded images with fixed sizes, so nothing jumps while loading.
- **Accessible:** keyboard-friendly menu, skip link, visible focus, alt text on every image, animations that respect reduced-motion settings.
- **Search-ready:** a title, description and share preview on every page, plus `sitemap.xml` and `robots.txt`.

## Screens

| Catalogue | About |
| --- | --- |
| ![Earrings catalogue](screenshots/catalogue.jpg) | ![About page](screenshots/about.jpg) |

| Contact | On a phone |
| --- | --- |
| ![Contact form](screenshots/contact.jpg) | <img src="screenshots/home-mobile.jpg" width="260" alt="Homepage on a phone"> <img src="screenshots/catalogue-mobile.jpg" width="260" alt="Catalogue on a phone"> |

## How it works

```mermaid
flowchart LR
    V["Retailer<br/>(phone or laptop)"] --> N["Netlify<br/>static pages + security headers"]
    N --> C["Catalogue pages"]
    N --> F["Contact form"]
    F -->|"spam checks"| NF["Netlify Forms"]
    NF --> E["Email to the team"]
    F --> T["Thank-you page<br/>with WhatsApp link"]
    C --> W["WhatsApp / Telegram"]
    E --> R["Team replies<br/>by WhatsApp, phone or email"]
    W --> R
```

Changes are deployed by Netlify automatically.

## Tech stack

| Area | Tools |
| --- | --- |
| Pages | HTML5, CSS3, JavaScript (no framework) |
| Hosting and forms | Netlify (continuous deployment from GitHub, Netlify Forms) |
| Libraries | intl-tel-input (phone field), Font Awesome (icons) |
| Messaging | WhatsApp, Telegram |

## Roadmap

1. **Catalogue filtering** by material, price and type.
2. **Backend and database** for products, stock and enquiries.
3. **Retailer dashboard** for orders and reorders.
4. **Google Reviews** on the site.
5. **Smart recommendations** for retailers.

## Contact

Business enquiries: the [contact page](https://wholesaleaccessorieshub.netlify.app/contact.html).

Website designed and built by [Ify-O](https://github.com/Ify-O).

© Wholesale Accessories Hub. All rights reserved.
