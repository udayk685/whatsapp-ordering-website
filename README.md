# Interactive Tap-to-Order Website (WhatsApp Ordering)

A responsive, single-page restaurant ordering site where customers **tap menu items to build a live cart** and send their order straight to the business's **WhatsApp** — no third-party delivery app, no commission.

**🔗 Live demo:** https://peppy-malabi-345bd8.netlify.app

## Features
- Tap-to-add menu with a live cart and quantity steppers
- Running total with a slide-up cart bar
- **"Order on WhatsApp"** generates a pre-filled `wa.me` message containing the full order
- Fully responsive, mobile-first layout
- **Zero dependencies** — plain HTML, CSS, and vanilla JavaScript
- Easy to reuse: the restaurant changes 2 config lines (WhatsApp number + name); the menu is a simple JS object

## Why it's useful
Small restaurants and cloud kitchens can take orders directly, avoiding the ~30% commission charged by delivery-app platforms.

## Tech
HTML5 · CSS3 · Vanilla JavaScript

## Run locally
Open `index.html` in a browser, or serve the folder:
```bash
python -m http.server 5500
```
