# ✨ SR ARTÉMORE — Luxury Press-On Nails E-Commerce Platform

<div align="center">

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-c9a96e.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Responsive Design](https://img.shields.io/badge/Design-Responsive-black?style=for-the-badge&logo=google-chrome&logoColor=c9a96e)](#responsive-design)

**High-End, Handcrafted Press-On Nails & Luxury Beauty E-Commerce Experience**

[View Demo](#-getting-started) • [Features](#-key-features) • [Design System](#-design-system--aesthetics) • [Architecture](#-project-architecture) • [Customization](#-customization-guide) • [Deployment](#-deployment)

</div>

---

## 📖 Overview

**SR ARTÉMORE** is an ultra-premium, single-page luxury e-commerce web application tailored specifically for artisan press-on nails, bespoke manicure kits, and luxury beauty accessories. 

Engineered with modern vanilla web technologies (HTML5, CSS3, and ES6+ JavaScript), this platform delivers a seamless, zero-dependency, ultra-fast shopping experience featuring editorial typography, custom physics-eased gold cursor interactions, fluid page transitions, dynamic cart state management, and an end-to-end multi-step checkout workflow.

---

## 💎 Key Features

### 🛍️ E-Commerce & Shopping Experience
- **Single Page Application (SPA) Routing**: Instant transitions between Home, Catalog, Product Detail, Cart, Checkout, Order Success, About, and Contact pages with zero page reloads.
- **Dynamic Product Catalog & Filtering**:
  - Filter by nail shapes & categories: `Long Almond`, `Long Square`, `Short Almond`, `Short Square`, `Jewellery`, and `Sale`.
  - Dynamic badge tags (`NEW`, `SALE`).
  - Discount calculation with original vs. sale pricing display.
- **Rich Product Detail View (`page-detail`)**:
  - Interactive multi-angle image gallery with live thumbnail switching.
  - Sizing matrix selector (`XS`, `S`, `M`, `L`, and `Custom` sizing).
  - Quantity modifier (`+` / `-`).
  - Direct "Add to Cart" and instant "Buy Now" checkout triggers.
  - Interactive accordions: What's Included, Application Guide, Sizing Chart, and Shipping & Returns.
  - Recommended / Related Products carousel.
- **Full-Featured Cart System (`page-cart`)**:
  - Real-time cart state with live quantity adjustment and item removal.
  - Dynamic subtotal, estimated shipping calculation, and promo code discount application.
  - Empty cart state with intuitive call-to-action back to the shop.
- **Interactive Multi-Step Checkout (`page-checkout`)**:
  - Contact details (Email, Phone) and structured Shipping Address form.
  - Shipping method selection (Standard Shipping vs. Express Courier).
  - Flexible payment options: **UPI / QR Code**, **Credit / Debit Cards**, **Net Banking**, and **Cash on Delivery (COD)**.
  - Live order summary sidebar recalculating item subtotals and grand totals.
- **Order Confirmation & Success Screen (`page-success`)**:
  - Auto-generated unique order reference number (`#SRA-XXXXX`).
  - Delivery estimate timeline and order review summary.

### 🎨 Visual & Interactive Design
- **Custom Dual-Element Gold Cursor**: Smooth magnetic physics cursor (`.cursor` dot + `.cursor-ring`) with blend modes for enhanced desktop interactivity.
- **Editorial Luxury Typography**: Harmonious pairing of *Cormorant Garamond* (editorial serif) and *Jost* (modern minimalist sans-serif).
- **Toast Notification Engine**: Animated slide-in feedback notifications on user actions (e.g., item added to cart, coupon applied, message sent).
- **Announcement Bar**: Smooth scrolling marquee for promotions, sales, and announcements.
- **Customer Trust & Engagement**:
  - Artisan Craftsmanship showcase.
  - Customer review cards with star ratings.
  - Instagram Community gallery showcase.
  - Newsletter subscription capture with validation.
  - Comprehensive FAQ accordion on the Contact page.

---

## 🎨 Design System & Aesthetics

### Color Palette

| Token | Hex Value | Preview | Usage |
|---|---|---|---|
| `--black` | `#0a0a0a` | `■` `#0a0a0a` | Deep obsidian background, hero headers, primary buttons |
| `--white` | `#fafaf7` | `■` `#fafaf7` | Alabaster body background, clean card canvas |
| `--cream` | `#f5f0e8` | `■` `#f5f0e8` | Warm sand accent surfaces, subtle section backgrounds |
| `--gold` | `#c9a96e` | `■` `#c9a96e` | Champagne gold accents, active badges, cursor, borders |
| `--gold-light` | `#e8d5b0` | `■` `#e8d5b0` | Subtle gold hover tints, announcement text highlights |
| `--gold-dark` | `#9a7a45` | `■` `#9a7a45` | High-contrast gold borders, active states |
| `--text` | `#1a1a1a` | `■` `#1a1a1a` | High-readability primary body text |
| `--text-muted` | `#6b6b6b` | `■` `#6b6b6b` | Secondary captions, category tags, subtitles |
| `--border` | `#e8e0d0` | `■` `#e8e0d0` | Soft dividers, form field borders, card borders |

### Typography

- **Headings & Editorial Display**: [`Cormorant Garamond`](https://fonts.google.com/specimen/Cormorant+Garamond) (300, 400, 500, 600, Italic)
- **Body & Interface Elements**: [`Jost`](https://fonts.google.com/specimen/Jost) (300, 400, 500, 600)

---

## 📁 Project Architecture

```plaintext
ecommerce-template/
├── index.html                  # Standard entrypoint for web servers & hosting
├── sr-artemore-v2- Site.html   # Standalone luxury template distribution
├── README.md                   # Comprehensive project documentation
└── .gitignore                  # Git ignore rules for clean repository state
```

### Application Page Structure

```mermaid
graph TD
    A[index.html / Root SPA] --> B[Header & Navigation Bar]
    A --> C[Announcement Ticker]
    A --> D[Dynamic Pages Container]
    A --> E[Toast Notification Layer]
    A --> F[Footer & Newsletter]
    
    D --> D1[page-home: Hero, Categories, Bestsellers, Reviews]
    D --> D2[page-products: Catalog & Category Filter System]
    D --> D3[page-detail: Product Gallery, Sizing, Accordions]
    D --> D4[page-cart: Cart Manager, Promo Codes, Totals]
    D --> D5[page-checkout: Shipping Info, Payment Gateways]
    D --> D6[page-success: Order ID & Confirmation Breakdown]
    D --> D7[page-about: Brand Story & Artisan Craftsmanship]
    D --> D8[page-contact: Inquiries Form, Contact Details, FAQs]
```

---

## 🚀 Getting Started

### Prerequisites
No build tools or package managers are required. All assets, styles, and scripts are self-contained.

### Running Locally

1. **Clone the repository**:
   ```bash
   git clone https://github.com/sujeet21git/ecommerce-template.git
   cd "ecommerce template"
   ```

2. **Open in any modern browser**:
   - **Direct File**: Simply double click `index.html` or `sr-artemore-v2- Site.html`.
   - **VS Code Live Server**: Right click `index.html` → *Open with Live Server*.
   - **Python Built-in HTTP Server**:
     ```bash
     python3 -m http.server 8000
     ```
     Navigate to `http://localhost:8000` in your browser.
   - **Node.js `npx serve`**:
     ```bash
     npx serve .
     ```

---

## 🛠️ Customization Guide

### 1. Adding or Modifying Products
All products are stored in the JavaScript `products` array inside `index.html` (or `sr-artemore-v2- Site.html`). To add a new product:

```javascript
{
  id: 13,
  name: "Celestial Quartz — Almond Medium",
  short: "Celestial Quartz",
  price: 1399,
  oldprice: 1699,
  category: "Long Almond",   // Options: 'Long Almond', 'Long Square', 'Short Almond', 'Short Square', 'Jewellery'
  badge: "new",              // Options: 'new', 'sale', or null
  img: "data:image/jpeg;base64,...", // Or URL: "assets/images/product.jpg"
  desc: "Handcrafted shimmering quartz finish with 24k gold leaf accents."
}
```

### 2. Updating Brand Information & Contact Details
- **Brand Name**: Search for `SR ARTÉMORE` to customize brand name and logo text.
- **Announcement Message**: Modify `.announce-inner` text blocks for seasonal sales or free shipping thresholds.
- **Contact Details**: Update the email, phone/WhatsApp, and studio address in `page-contact` and the footer.

### 3. Integrating a Live Payment Gateway
In `page-checkout`, replace the simulation handler `placeOrder()` with your payment provider SDK:
- **Razorpay**: Integrate `RazorpayCheckout` script.
- **Stripe**: Initialize `@stripe/stripe-js` or Stripe Elements.
- **PayPal**: Embed PayPal JavaScript SDK buttons.

---

## 🌐 Deployment

This project can be deployed instantly to any static site hosting service:

### GitHub Pages
1. Push your repository to GitHub:
   ```bash
   git push -u origin main
   ```
2. Navigate to your repository **Settings** → **Pages**.
3. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
4. Your website will be live at `https://<your-username>.github.io/<repo-name>/`.

### Vercel
```bash
npx vercel
```

### Netlify
Drag and drop the project folder directly onto [Netlify Drop](https://app.netlify.com/drop) or connect your GitHub repository.

---

## 📱 Responsive & Cross-Browser Compatibility

- **Desktop**: Optimized for 1080p, 2K, 4K displays with interactive custom cursor and hover elevation.
- **Tablet & Mobile**: Responsive flex/grid layouts with native touch gestures and mobile-friendly touch targets.
- **Browser Support**: Chrome, Safari, Firefox, Edge, Opera, and iOS/Android mobile browsers.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) — free to use for personal, educational, and commercial e-commerce projects.

---

<div align="center">
  <sub>Crafted with passion for luxury, elegance, and modern web design.</sub>
</div>
