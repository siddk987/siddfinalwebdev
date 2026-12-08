# Café De Piccolo — Sector 9, Chandigarh

A responsive, multi-page static website built exclusively with **HTML5** and **CSS3** (zero JavaScript) for **Café De Piccolo**, Sector 9, Chandigarh.

---

## Business Details (From Supplied Google Maps Snapshot)

- **Name:** Café De Piccolo
- **Address:** SCO 61-62-63, Madhya Marg, 9D, Sector 9, Chandigarh, 160009, India
- **Telephone:** [+91 83939 36263](tel:+918393936263)
- **Google Maps Listing:** <https://maps.app.goo.gl/DKwmE9Ed58E5bBZN6>
- **Google Maps Snapshot:** 4.6 ★ rating · 945 reviews · ₹400–₹1,400 per person · Open listing closes 10:30 PM *(verify live hours before visiting)*

---

## Project Structure

```text
final website dev project/
├── index.html          # Home page (hero, snapshot cards, about, highlights, menu categories, experience, gallery preview, location)
├── about.html          # Editorial About Us page with alternating left/right photo stories
├── menu.html           # Complete 20-category menu with sticky anchor navigation & photographed dishes
├── gallery.html        # Asymmetrical masonry gallery across 5 visual categories
├── experience.html     # Google Maps highlights, 6 visitor pillars & public directory links
├── contact.html        # 5 contact/reservation cards + embedded Google Maps iframe
├── css/
│   └── style.css       # Shared stylesheet (CSS variables, Grid, Flexbox, responsive media queries)
├── images/             # 29 cropped authentic café photographs extracted from reference screenshots
└── README.md           # Project documentation
```

---

## Pages Overview

1. **`index.html` — Home**: Illuminated exterior hero, 4 Google Maps quick-info cards, About introduction, 4 signature highlight cards (*Cappuccino*, *Avocado Toast*, *Cold Coffee*, *English Breakfast*), 4 menu category cards on a forest-green showcase band, 6 café experience cards, 6-photo gallery strip, and location preview with embedded map.
2. **`about.html` — About Us**: Editorial storytelling covering brand identity, Sector 9D surroundings, checkerboard floors and vintage décor, warm lighting, seating comfort, and coffee/kitchen variety.
3. **`menu.html` — Complete Menu**: Secondary sticky category jump bar, 6 photographed signature cards, and all **20 menu categories** (*Hot Drinks, Hot Favourites, Teas, Coffee Ice Blends, Non-Coffee Beverages, Refreshers, Small Plates, Breakfast, Salads, Soups, Burgers, Sandwiches, Pasta, Piccolo Specials, Homemade Thin-Crust Pizza, Spanish Paella, Waffles, French Crêpes, Pancakes, Desserts*) with prices transcribed from the supplied menu photographs.
4. **`gallery.html` — Photo Gallery**: Asymmetrical CSS Grid masonry layout organized into **A. Exterior**, **B. Interiors**, **C. Coffee & Beverages**, **D. Food**, and **E. Desserts**.
5. **`experience.html` — Experience & Highlights**: Separately presents the Google Maps snapshot metrics, 6 photo-backed experience cards, verified visitor themes (*What Visitors Appreciate*), and links to Google Maps, District, Zomato, Magicpin, and Tripadvisor.
6. **`contact.html` — Contact & Location**: Contact cards for address, clickable `tel:` link, Google Maps directions, opening schedule advisory, and reservations (phone/external listing), plus an embedded Google Map.

---

## Design System

### Colour Palette
- **Primary:** Forest Green (`#17372D` / `#112A22`), Deep Charcoal (`#1E211C`), Warm Ivory (`#F7F1E7`)
- **Secondary:** Vintage Beige (`#E9DCC8`), Soft Sage (`#A7AD91`), Warm Grey (`#77756E`), Pure White (`#FFFFFF`)
- **Accents:** Muted Gold (`#BE9A5B`), Terracotta (`#B87561`)

### Typography (Google Fonts)
- **Cormorant Garamond** — Display titles, hero heading, brand wordmark, and section headers
- **Manrope** — Body paragraphs, descriptions, and contact information
- **DM Sans** — Navigation links, buttons, micro-headings, labels, and menu prices
- **Lora (Italic)** — Taglines and editorial quotes

### Technical Highlights
- **HTML5 & CSS3 Only:** No JavaScript, frameworks, or external libraries (aside from Google Fonts and the Google Maps embed).
- **Pure-CSS Mobile Navigation:** Uses a hidden checkbox (`#nav-toggle`) and `:checked ~` sibling selector for responsive mobile menus.
- **Responsive Breakpoints:** Adapts across desktop, tablet, and mobile viewports (`1080px`, `900px`, `640px`).
- **Accessibility:** Semantic landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<footer>`), skip-to-content link, `:focus-visible` outlines, `aria-current="page"`, and descriptive `alt` text on all 29 images.

---

## How to Run Locally

1. Ensure the folder structure (`index.html`, `*.html`, `css/style.css`, `images/`) stays intact.
2. Double-click **`index.html`** (or open it in any modern web browser).
3. An internet connection is only needed to load Google Fonts and the embedded Google Map on `index.html` and `contact.html`.
