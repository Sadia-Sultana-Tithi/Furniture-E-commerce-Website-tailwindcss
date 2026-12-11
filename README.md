# Stop, get & furnish: Furniture E-commerce Website

A multi-page, responsive furniture-store front end built with **HTML, Tailwind CSS and a little vanilla JavaScript**.

![Home page](screenshots/home-desktop.jpg)

## Pages

| Page | What it contains |
|---|---|
| [`index.html`](src/index.html) | hero with an interactive category picker (Tables, Chairs, Beds, Interiors, Sofas swap the hero image), editorial banners, product cards, a featured product, sale items, newsletter sign-up |
| [`shop.html`](src/shop.html) | category tiles (New In, Tables, Sofas, Chairs, Decors, Dining Room, Living Room) and popular products |
| [`chairs.html`](src/chairs.html) | category listing with category tabs, a product grid and pagination |
| [`chairdescription.html`](src/chairdescription.html) | product page: large product image, colour options, price with discount, add-to-basket / buy-now actions, delivery, guarantee and returns sections |
| [`about.html`](src/about.html) | brand story, values and a call-to-action |
| [`contact.html`](src/contact.html) | contact form with client-side validation and store information |

<p align="center">
  <img src="screenshots/shop.jpg" width="49%" alt="Shop page">
  <img src="screenshots/product.jpg" width="49%" alt="Product page">
</p>

## Features

- **Responsive**: layouts stack on phones and tablets using Tailwind's `sm:`, `md:` and `lg:` breakpoints (no horizontal scrolling at 390 px width)
- Interactive hero category picker and a contact form with validation, both in vanilla JavaScript
- Consistent navigation, breadcrumbs and footer across all pages
- Optimised images: photos are resized to at most 1600 px and saved as progressive JPEGs (about 6 MB in total instead of 64 MB), so pages load quickly
- All links are relative, so the site works when opened locally and on GitHub Pages

<p align="center"><img src="screenshots/home-mobile.jpg" width="260" alt="Mobile view"></p>

## Run locally

No build step is needed, because Tailwind CSS is loaded from a CDN.

```bash
git clone https://github.com/Sadia-Sultana-Tithi/Furniture-E-commerce-Website-tailwindcss.git
cd Furniture-E-commerce-Website-tailwindcss/src
python3 -m http.server 8000     # then open http://localhost:8000
```

You can also open `src/index.html` directly in a browser. `package.json` contains an optional Tailwind CLI watch script (`npm run dev`) for compiling `input.css` to `output.css`.

## Built with

HTML5 · Tailwind CSS · JavaScript (ES6)

## Possible next steps

- Generate the product cards from a JSON catalogue and add a working cart (for example with `localStorage`)
- Category pages for tables, sofas and decor based on the chairs template
- Self-host Tailwind through the CLI build to shrink the CSS

## Author

[Sadia Sultana](https://github.com/Sadia-Sultana-Tithi)

Photos are used for a non-commercial portfolio project.
