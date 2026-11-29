# MYTICKET — Premium Ticket Booking Website

> **Your Tickets. Your Experiences.**

A complete, modern, responsive ticket booking website built using **HTML5, CSS3, and Vanilla JavaScript** — no frameworks, no backend, no database. All demo data is persisted in the browser via `localStorage`.

## Theme

Premium **Black & Gold** luxury aesthetic.

| Token              | Value     |
|--------------------|-----------|
| Main Background    | `#080808` |
| Secondary Background| `#121212`|
| Card Background    | `#1B1B1B` |
| Primary Gold       | `#D4AF37` |
| Light Gold         | `#F5D76E` |
| Dark Gold          | `#997515` |
| Main Text          | `#FFFFFF` |
| Secondary Text     | `#B8B8B8` |
| Border             | `#3A3020` |

## Pages

| Page                  | File                      |
|-----------------------|---------------------------|
| Homepage              | `index.html`              |
| Explore Events        | `events.html`             |
| Movies                | `movies.html`             |
| Concerts              | `concerts.html`           |
| Sports                | `sports.html`             |
| Theatre               | `theatre.html`            |
| Comedy Shows          | `comedy.html`             |
| Event Details         | `event-details.html`      |
| Ticket Booking        | `booking.html`            |
| My Bookings           | `my-bookings.html`        |
| Digital Ticket        | `ticket.html`             |
| Login                 | `login.html`              |
| Register              | `register.html`           |
| User Profile          | `profile.html`            |
| Admin Dashboard       | `admin.html`              |

## Project Structure

```
MYTICKET/
├── index.html
├── events.html
├── movies.html
├── concerts.html
├── sports.html
├── theatre.html
├── comedy.html
├── event-details.html
├── booking.html
├── my-bookings.html
├── ticket.html
├── login.html
├── register.html
├── profile.html
├── admin.html
├── css/
│   ├── style.css          (main styles)
│   ├── responsive.css     (media queries)
│   └── admin.css          (admin dashboard)
├── js/
│   ├── storage.js         (localStorage data layer + seed data)
│   ├── main.js            (navbar, footer, notifications, icons)
│   ├── events.js          (card rendering, search, filters, sorting)
│   ├── booking.js         (seat selection, pricing, checkout)
│   ├── auth.js            (login, register, profile)
│   └── admin.js           (admin dashboard logic)
└── README.md
```

## Features

- **Homepage**: Cinematic hero with animated particles, search bar with live suggestions, trending events, category sections, special offers, recommended events.
- **Event Browsing**: Search by name/city, filter by category/date/price, sort by popularity/price/date.
- **Event Details**: Full poster, description, venue, date, time, ticket tiers, available seats.
- **Booking System**: Interactive seat map (green = available, gold = selected, red = booked), date/time selection, ticket categories, quantity selector, coupon codes, 18% GST calculation, final total.
- **My Bookings**: View all bookings, search/filter, cancel bookings, download tickets.
- **Digital Ticket**: Animated ticket with event poster, details, CSS-generated QR-style graphic, print/download support. Clearly labelled as a demo pass.
- **Authentication**: Frontend-only login/register with form validation, show/hide password, remember me, profile page. Uses `btoa()` encoding — NOT secure, demo only.
- **Admin Dashboard**: Stats overview (events, users, bookings, revenue), full CRUD for events (add/edit/delete with image preview), booking management, user management.

## Demo Coupon Codes

| Code          | Discount       |
|---------------|----------------|
| `MYTICKET10`  | 10% off        |
| `GOLD20`      | 20% off        |
| `FLAT200`     | ₹200 off       |
| `FIRST50`     | ₹50 off        |

## How to Run

### Option 1: VS Code Live Server (recommended)

1. Open the project folder in VS Code.
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click `index.html` → **Open with Live Server**.
4. The site opens in your browser at `http://127.0.0.1:5500`.

### Option 2: Direct browser

Open `index.html` directly in any modern browser. All features work without a server.

## Important Disclaimers

- **Frontend-only demo**: No backend, no database, no real payments.
- **Authentication is not secure**: Passwords are encoded with `btoa()`, not hashed. Do not use real passwords.
- **Admin has no role protection**: The dashboard is accessible to anyone.
- **Bookings are simulated**: Stored in `localStorage` and cleared when browser data is reset.
- **Digital tickets are not valid entry passes**: They are demo credentials for frontend demonstration.
- **Images**: Event images use Picsum Photos (seeded placeholders) for demo purposes.

## Tech Stack

- HTML5 (semantic markup)
- CSS3 (Flexbox, Grid, custom properties, animations, media queries)
- Vanilla JavaScript (ES6+, no dependencies)
- `localStorage` for data persistence
- Google Fonts (Playfair Display + Poppins)

## Browser Support

Works in all modern browsers: Chrome, Firefox, Safari, Edge (latest versions). Responsive from 360px to 1920px+.
