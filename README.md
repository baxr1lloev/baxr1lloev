<p align="center">
  <img src="assets/hero.svg" alt="Badriddin Baxrilloev — Fullstack developer" width="100%">
</p>

<p align="center">
  <a href="https://baxrilloev.vercel.app"><img src="https://img.shields.io/badge/Portfolio-baxrilloev.vercel.app-ff8a3d?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://t.me/baxrilloev"><img src="https://img.shields.io/badge/Telegram-@baxrilloev-26a5e4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:bbaxrilloev@gmail.com"><img src="https://img.shields.io/badge/Email-bbaxrilloev@gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://green-api.com/certificates/developer/df43c968e3bc47b4.pdf"><img src="https://img.shields.io/badge/GREEN--API-certified_developer-3d9a05?style=for-the-badge" alt="GREEN-API certified developer"></a>
</p>

### ⚡ Why work with me

- **I ship whole products, not just tickets.** Navbatsiz below is mine end to end: two native apps in the App Store,
  the web app, staff Telegram bot, owner cabinet, payments, server, backups and CI/CD.
- **I write tested code.** 6,000+ backend tests on PostgreSQL, 1,700+ guest app, 900+ business app and 850+ web tests;
  every server deploy ends with a health check.
- **I handle money and concurrency carefully.** Payme, Click and Rahmat (Multicard) payments with refunds, built against the providers' sandboxes;
  orders guarded by row and advisory locks.
- **I build for real people in real languages.** Interfaces in Uzbek (Latin and Cyrillic), Russian and English.
- Almost 2 years of commercial experience at Osiyo Tech · Computer Science student · open to remote work.

---

## 🍽 Navbatsiz — order ahead, skip the queue

<table>
<tr>
<td width="34%" align="center" valign="top">
  <img src="assets/promo.gif" alt="Navbatsiz: order, pay, pick up by number" width="260">
</td>
<td width="66%" valign="top">

**[navbatsiz.app](https://navbatsiz.app)** · [company site](https://business.navbatsiz.app) · private repository<br>
App Store: **[Navbatsiz](https://apps.apple.com/uz/app/navbatsiz/id6840022818)** for guests ·
**[Navbatsiz Business](https://apps.apple.com/uz/app/navbatsiz-business/id6840022184)** for venue staff

A food pre-order and table-ordering platform for cafés in Uzbekistan. Guests order and pay
from their phone and pick up by number, or scan the QR code on the table and order from their seat.
Staff get every order in their app, in Telegram, on web screens, on the kitchen screen and on a TV board.

- 📲 **Two native apps** on Expo / React Native: both live in the App Store (Uzbekistan) and in closed testing
  on Google Play. New in guest app 1.1: the iOS 26 Liquid Glass tab bar, the order on the
  Lock Screen and in the Dynamic Island (Live Activity over APNs), table booking on the floor plan,
  orders as tickets and receipts, over-the-air updates, anonymous crash reports; 4 languages
- 🧑‍💼 **Business app** for owners, managers, cashiers and waiters: screens by role on iPhone and iPad,
  push for calls and orders, the hall, bills and payments, pickup QR scanner, stop-list, bookings
- 📱 **Web app**, also a Telegram Mini App: catalog, cart, live order status, SMS sign-in,
  one-time pickup QR, an open bill at the table, 4 languages
- 🪑 **Live hall**: the venue's own floor plan with free and taken tables and guest counts,
  refreshed every 30 s; guests book a table right on the plan and get a booking ticket
- 🧑‍🍳 **Waiter web screens**: the hall as tiles, calls answered in one tap, payment in four taps,
  the check beside the menu while ordering; shifts, zones and order routing
- 🤖 **Telegram bot** for staff: live order cards, waiter calls that open an order for the guest who called,
  menu import from text, Excel or a photo of a paper menu (Claude API)
- 📊 **Owner cabinet**: menu, printable QR signs, roles and permissions, reports with Excel
  export, an action log, feature plans per venue
- 💳 Payme, Click and Rahmat (Multicard) payments and refunds, built and tested against the providers' sandboxes · 🍳 kitchen display · 📺 TV board
- 🔌 **iiko POS integration** in progress: menu and stop-list sync from iiko is built and tested, waiting for a pilot venue
- 🛡 6,000+ backend tests, 3,500+ app and web tests · CI on GitHub Actions · encrypted nightly backups to Cloudflare R2

`Expo / React Native` `Next.js 16` `React 19` `TypeScript` `Django 5 / DRF` `PostgreSQL` `Redis` `Docker Compose` `Cloudflare Tunnel & R2` `Vercel`

</td>
</tr>
</table>

<table>
<tr>
<td width="25%" align="center" valign="top"><img src="assets/app_catalog.jpg" alt="Navbatsiz app: catalog" width="100%"><br><sub>Catalog: places, categories, filters</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/app_venue.jpg" alt="Navbatsiz app: venue page" width="100%"><br><sub>Venue: booking ticket, map, repeat order</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/app_booking.jpg" alt="Navbatsiz app: table booking on the hall plan" width="100%"><br><sub>Booking: pick a table on the plan</sub></td>
<td width="25%" align="center" valign="top"><img src="assets/app_orders.jpg" alt="Navbatsiz app: orders as tickets and receipts" width="100%"><br><sub>Orders: the live ticket and receipts</sub></td>
</tr>
<tr>
<td colspan="4" align="center"><sub>Screens of the guest app 1.1 on iPhone. «Navbatsiz test» is our own test venue, not a customer.</sub></td>
</tr>
</table>

<p align="center">
  <a href="https://business.navbatsiz.app"><img src="assets/site.gif" alt="Navbatsiz company website" width="100%"></a><br>
  <sub>Company website: six scenes you can touch · Next.js 16, React 19, a hand-written tween kit, Lenis</sub>
</p>

---

## 💌 Taklif — online invitations that open like a real envelope

<table>
<tr>
<td width="34%" align="center" valign="top">
  <img src="assets/taklif_hero.jpg" alt="Taklif: the landing page on a phone" width="260">
</td>
<td width="66%" valign="top">

**[taklif-puce.vercel.app](https://taklif-puce.vercel.app)** · private repository

My own product, live in production: an online invitation constructor for Uzbekistan.
The host picks a template, makes it their own and sends guests one link. The guest taps the wax seal,
the envelope opens, the invitation slides out, and the guest answers whether they are coming.

- 🎨 **37 templates** for weddings, nikoh, birthdays, jubilees, family days, business events and holidays,
  the art drawn in code as SVG; 7 palettes and 7 heading fonts
- ✉️ **Three ways to open**: an envelope sealed with wax that carries the initials from the names, doors or a scroll;
  gold dust, petals, confetti or snow on top; the 3D envelope on the landing page runs on three.js
- 🛠 **Constructor** with a live phone preview and autosave: greeting, countdown, programme of the day,
  place and map, dress code and a photo gallery switch on and off and change order; up to 6 own photos;
  ready greetings typed out for the occasion
- 🌐 Invitations in Russian, Uzbek (Latin) and English
- 🙋 **Guest answers**: name, yes or no, how many people, a wish; the guest can change the answer later,
  the host sees every answer and the totals on a private management page, no account needed
- 💳 Publishing from 200 000 soum: paid options add to a running total, capped at 400 000 soum;
  Payme and Click checkout built and covered by tests
- 🔐 One Next.js app with the API in route handlers and PostgreSQL; the host's edit link is a 32-byte
  secret token kept only as a SHA-256 hash · 240 tests on Vitest

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `three.js` `Zod` `Vitest` `Vercel`

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/taklif_envelope_sealed.jpg" alt="Taklif: an envelope closed with a wax seal" width="100%"><br><sub>The envelope, closed with a wax seal</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/taklif_envelope_open.jpg" alt="Taklif: the invitation out of the opened envelope" width="100%"><br><sub>One tap: the invitation slides out</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="assets/taklif_constructor.jpg" alt="Taklif constructor: blocks, effects and opening on the left, the phone preview in the middle, text and photos on the right" width="100%"><br><sub>The constructor: every change shows at once in the phone, the total price stays in sight. Names in the screenshots are the templates' samples.</sub></td>
</tr>
</table>

---

## 🚀 More work

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="https://baxr1lloev.github.io/m4-s58-teardown/"><img src="https://github.com/baxr1lloev/m4-s58-teardown/raw/main/docs/m4.gif" alt="BMW M4 scroll teardown" width="100%"></a>
</td>
<td width="50%" valign="top">

#### 🏎 BMW M4 — scroll teardown
**[Open and scroll](https://baxr1lloev.github.io/m4-s58-teardown/)** · [code](https://github.com/baxr1lloev/m4-s58-teardown)

A black M4 Competition (G82) in a dark studio. Scrolling dissolves the body into x-ray; the S58
inside runs from its real dimensions (bore 84 × stroke 90 mm, firing order 1‑5‑3‑6‑2‑4), then
lifts out of the bay and comes apart.

- The scroll is the timeline: one pure `render(t)` drives camera, dissolve and explode
- GLSL dissolve and fresnel x-ray over a glTF model; the engine is procedural, posed from one crank angle
- **three.js · GLSL · glTF / meshopt · GitHub Pages**

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://plane-ruby-five.vercel.app"><img src="assets/plane.gif" alt="Outland Travel" width="100%"></a>

**✈️ Outland Travel** — premium airline landing with a 192-frame scroll-driven canvas animation.<br>
`Next.js 16` `TypeScript` `GSAP` `Framer Motion`<br>
[Live](https://plane-ruby-five.vercel.app) · [Code](https://github.com/baxr1lloev/plane_outlandtravel)
</td>
<td width="50%" valign="top">
  <a href="https://yangisamarkand.vercel.app"><img src="assets/yangi.gif" alt="Yangi Samarqand" width="100%"></a>

**🏛 Yangi Samarqand** — website of the Center for Entrepreneurship Development in Samarkand:
3 languages, content from Django admin, CI/CD to Azure.<br>
`Next.js 16` `React 19` `Django REST` `GSAP`<br>
[Live](https://yangisamarkand.vercel.app) · [Code](https://github.com/baxr1lloev/yangisamarkand)
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://baxr1lloev-max-chat.vercel.app"><img src="assets/max_desktop.jpg" alt="MAX Chat on desktop" width="72%"></a>
  <a href="https://baxr1lloev-max-chat.vercel.app"><img src="assets/max_mobile.png" alt="MAX Chat on a phone" width="24%"></a>

**💬 MAX Chat** — web chat that sends and receives MAX messenger messages through GREEN-API,
desktop and mobile layouts, covered by tests.<br>
`React 19` `TypeScript` `Vite` `Vitest`<br>
[Live](https://baxr1lloev-max-chat.vercel.app) · [Code](https://github.com/baxr1lloev/green-api-max-chat)
</td>
<td width="50%" valign="top">

**🏫 Maktab Infra** — Telegram Mini App + bot for reporting school infrastructure problems:
HMAC-verified requests, a photo pipeline, moderation and before/after posts in a Telegram channel.<br>
`Next.js 16` `Prisma` `PostgreSQL` `Telegraf`<br>
[Code](https://github.com/baxr1lloev/maktab-info)

**🚗 Million Motors** — landing page for a car and EV dealership.<br>
`Next.js` `Tailwind CSS` `Framer Motion`<br>
[Live](https://millionmotors.vercel.app) · [Code](https://github.com/baxr1lloev/millionmotors)

</td>
</tr>
</table>

---

## 🧰 Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=f7df1e)
![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb)
![Next.js](https://img.shields.io/badge/Next.js-000?style=flat-square&logo=next.js)
![React Native](https://img.shields.io/badge/React_Native_&_Expo-20232a?style=flat-square&logo=expo&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-593d88?style=flat-square&logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0f172a?style=flat-square&logo=tailwindcss)
![GSAP](https://img.shields.io/badge/GSAP-0ae448?style=flat-square&logo=greensock&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-000?style=flat-square&logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Django](https://img.shields.io/badge/Django_REST-092e20?style=flat-square&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2d3748?style=flat-square&logo=prisma)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-f38020?style=flat-square&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000?style=flat-square&logo=vercel)
![Telegram Bots](https://img.shields.io/badge/Telegram_Bots_&_Mini_Apps-26a5e4?style=flat-square&logo=telegram&logoColor=white)

## 🏅 Certificates

- [**GREEN-API Certified Developer**](https://green-api.com/certificates/developer/df43c968e3bc47b4.pdf) —
  integration and chatbot development on GREEN-API · No. 2244346, October 2026

## 📫 Let's talk

Open to remote full-time or contract work. More of my work, in 3D: **[baxrilloev.vercel.app](https://baxrilloev.vercel.app)** ([source](https://github.com/baxr1lloev/portfolio)).
The fastest way to reach me is [Telegram @baxrilloev](https://t.me/baxrilloev); email works too — [bbaxrilloev@gmail.com](mailto:bbaxrilloev@gmail.com).
