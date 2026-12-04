# Proteam Fitness

Website for **Proteam Fitness**, a high-energy gym in Vesu, Surat. Visitors can explore programs, trainers, membership plans and the class schedule, check their BMI, and book a free trial over WhatsApp.

This repository contains the **production build** (static site) prepared for Hostinger.

## Features

- Hero, about and gallery sections
- Programs: Strength Training, HIIT & Cardio, Personal Training
- Trainer profiles
- Membership plans: Basic, Premium and Elite
- Class schedule
- BMI calculator
- Member testimonials
- Free trial booking form that opens WhatsApp with the name and phone filled in
- Google Maps location embed and contact section
- Mobile-first, dark theme with red and orange accents

## Tech Stack

- React single-page app compiled with Vite (hashed assets in `assets/`)
- Tailwind CSS utility classes, Radix UI, Lucide icons
- Wouter for client-side routing
- Google Fonts: Inter

## Project Structure

```
.
├── index.html            # App entry and meta tags
├── assets/               # Compiled JS and CSS bundles
├── hero-bg.png           # Hero background
├── about-1.png, about-2.png
├── gallery-1.png ... gallery-3.png
├── trainer-1.png ... trainer-4.png
├── opengraph.jpg         # Social share image
├── favicon.svg
└── robots.txt
```

## Deployment (Hostinger)

1. Log in to hPanel and open **File Manager**.
2. Upload the contents of this repo into `public_html/` (the files, not the folder).
3. Add an `.htaccess` file in `public_html/` so page refreshes and direct links do not give a 404:

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

4. Open your domain and check that the site loads.

Any static host also works (Netlify, Vercel, Cloudflare Pages, Nginx with `try_files $uri /index.html`).

## Before Going Live

- The page title and description in `index.html` still say "built on Replit. Update this description". Replace them with real text for SEO and link previews.
- The images are large PNGs (about 1 to 1.5 MB each, 14 MB in total). Converting them to WebP will make the site load much faster.
- The footer says © 2024. Update the year if needed.
- Check that the WhatsApp number and the Google Maps embed point to the correct gym.
