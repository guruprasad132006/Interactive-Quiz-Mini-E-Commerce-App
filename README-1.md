# TechKart — Mini E-Commerce App

A responsive single-page product catalogue and interactive shopping cart web application built with HTML, CSS, and vanilla JavaScript.

## Features Implemented
1. **Product Catalogue (`products`)**: Stores 8 electronics and workspace products with numeric `id`, `name`, `price`, and `category`, plus category filter buttons.
2. **Dynamic Rendering & Data Attributes**: Renders product cards dynamically with `data-product-id` attributes on each **Add to Cart** button.
3. **Cart State Management**: Maintains a `cart` object keyed by product ID with `addToCart(id)`, `changeQuantity(id, delta)`, and `removeItem(id)`.
4. **Totals & INR Formatting**: Uses `Array.prototype.reduce()` to calculate the subtotal, applies a delivery fee (`₹99` below `₹2,000`, free above `₹2,000`) and a `10%` discount for orders above `₹5,000`, and formats all amounts with `toLocaleString('en-IN', { style: 'currency', currency: 'INR' })`.
5. **Interactive Cart Table**: Displays item quantities (`+` / `-` buttons), line totals, remove actions, grand total, and a friendly empty-cart message.
6. **Checkout Preview Modal (`<dialog>`)**: Opens a native HTML `<dialog>` summarizing the order items and totals, clearly labeled as a demonstration with no real payment processing.
7. **Persistence & Responsive Layout**: Automatically saves and restores cart items in `localStorage` and adapts cleanly across desktop, tablet, and mobile screens.

## Project Structure
```text
mini-ecommerce-app/
├── index.html
├── style.css
├── script.js
└── README.md
```

## How to Publish on GitHub Pages
1. Create a new repository on GitHub (e.g., `mini-ecommerce-app`).
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the `main` branch.
3. Go to **Settings → Pages**, select **Deploy from a branch** (`main` / `/ (root)`), and click **Save**.
