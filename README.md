# 🛍️ ShopAI India — AI-Powered E-Commerce Frontend

> A fully static, front-end e-commerce demo showcasing how AI/ML can personalize the online shopping experience for Indian customers — smart recommendations, AI-generated product content, and a live conversational chatbot.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![No Build Step](https://img.shields.io/badge/Build-None%20required-success)

---

## 📖 Overview

**ShopAI India** is a vanilla HTML/CSS/JavaScript prototype of an Amazon/Flipkart-style e-commerce storefront, built to demonstrate **AI-driven personalization concepts** in retail:

- AI-generated, SEO-optimised product titles & descriptions
- Behaviour-based product recommendations
- Trending-product detection
- A live AI shopping assistant (chatbot)

The entire app runs client-side with **no backend or build tools required** — just open `index.html` in a browser. Product data, cart, and wishlist are handled in the browser (`localStorage`), making it ideal for demos, UI prototyping, or as a learning reference for AI-personalization UX patterns.

---

## ✨ Features

| Area | Description |
|---|---|
| 🏠 **Home Page** | Hero banners, category grid, trending products, AI-recommended picks, deals of the day |
| 🔍 **Product Catalog** | Browsing & filtering across 8 categories (Electronics, Fashion, Home & Living, Books, Sports, Beauty, Groceries, Toys) |
| 🤖 **AI Features Hub** | Dedicated page explaining 9 AI capabilities: behaviour analysis, AI-written descriptions, dynamic recommendations, marketing content generation, NLP search, chatbot support, SEO content, trend detection, and smart product comparison |
| 💬 **AI Chatbot** | Live conversational assistant powered by the **Gemini API**, with a rule-based fallback (`smartAI`) if the API is unreachable |
| 🛒 **Cart & Wishlist** | Add/remove items, quantity updates, persistent storage via `localStorage` |
| 💳 **Checkout Flow** | Multi-step checkout page (address, payment, order summary) |
| 🔐 **Login / Register** | Front-end auth UI (demo only, no real backend) |
| 🔥 **Deals Page** | Time-limited discount showcase |
| 📱 **Responsive Design** | Mobile-friendly layout using custom CSS (`style.css`, `pages.css`) |

---

## 🗂️ Project Structure

```
-ShopAI-frontend-/
├── index.html          # Home page
├── products.html        # Product listing / category browsing
├── cart.html            # Shopping cart
├── checkout.html        # Checkout flow
├── login.html           # Login / Register page
├── wishlist.html         # Saved / wishlisted products
├── deals.html           # Deals of the day
├── ai-features.html     # AI capabilities showcase + live demo
├── css/
│   ├── style.css        # Core site-wide styles
│   └── pages.css        # Page-specific styles
└── js/
    ├── app.js           # Cart, wishlist, search, UI state management
    ├── chatbot.js        # AI chatbot logic (Gemini API + fallback)
    └── data.js           # Product & category dataset
```

---

## 🚀 Getting Started

No installation or build step is required — this is a static site.

### Option 1: Open directly
Simply open `index.html` in your browser.

### Option 2: Run a local server (recommended)
Running via a local server avoids CORS/file-path quirks for some browsers:

```bash
# Using Python
python3 -m http.server 8000

# Using Node (http-server)
npx http-server .
```

Then visit `http://localhost:8000` in your browser.

---

## 🧠 Tech Stack

- **HTML5 / CSS3** — semantic markup, custom responsive styling
- **Vanilla JavaScript (ES6+)** — no frameworks, no bundler
- **Font Awesome** — icons
- **Google Fonts** (Rajdhani, Nunito) — typography
- **Google Gemini API** (`gemini-2.0-flash`) — powers the live AI chatbot
- **localStorage** — client-side persistence for cart & wishlist

---

## ⚠️ Security Note

The chatbot (`js/chatbot.js`) currently calls the Gemini API with a **hardcoded API key in client-side code**. This is fine for a local demo but is **not safe for production or public deployment**, since anyone can view and reuse the key from the browser's network tab or source.

Before deploying this publicly:
1. Remove the hardcoded key from `chatbot.js`.
2. Proxy the Gemini API call through your own backend/serverless function.
3. Store the real API key as a server-side environment variable/secret.
4. Regenerate/revoke the exposed key in Google AI Studio.

---

## 📌 Notes

- This is a **frontend-only prototype** — there is no real backend, database, or payment processing. Login, checkout, and orders are UI simulations.
- Product images are sourced from Unsplash placeholder URLs.
- Data (products/categories) lives entirely in `js/data.js` and can be edited directly to customize the catalog.

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request for bug fixes, new features, or UI improvements.

## 📄 License

No license specified yet. Consider adding one (e.g., MIT) if you plan to open this project up for reuse.
