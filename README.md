<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:ef4444,100:f97316&height=200&section=header&text=ProTeam%20Fitness&fontSize=48&fontColor=ffffff&fontAlignY=36&desc=Gym%20Website%20·%20Vesu%2C%20Surat&descAlignY=58&descSize=16&animation=fadeIn" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Radix%20UI-161618?style=for-the-badge&logo=radixui&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white" />
</p>

<p align="center">
  <a href="https://fenildigitech.github.io/ProTeam-Fitness/"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20Live%20Demo-Open%20Website-ef4444?style=for-the-badge" /></a>
  <a href="https://www.linkedin.com/in/fenilbp2301/"><img src="https://img.shields.io/badge/Built%20by-Fenil%20Patel-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

> Website for **ProTeam Fitness**, a high-energy gym in Vesu, Surat. Visitors explore programs, trainers, plans and the class schedule, check their BMI, and book a free trial on WhatsApp in seconds.

## ✨ Highlights

<table>
<tr><td width="50%" valign="top"><h3>💪 Programs</h3>Strength Training, HIIT & Cardio and Personal Training.</td><td width="50%" valign="top"><h3>🧑‍🏫 Trainers</h3>Trainer profiles with photos and specialties.</td></tr>
<tr><td width="50%" valign="top"><h3>💳 Membership Plans</h3>Basic, Premium and Elite — clear pricing at a glance.</td><td width="50%" valign="top"><h3>📅 Class Schedule</h3>Weekly timetable so members can plan their sessions.</td></tr>
<tr><td width="50%" valign="top"><h3>⚖️ BMI Calculator</h3>Instant BMI check with a friendly result.</td><td width="50%" valign="top"><h3>📲 Free Trial on WhatsApp</h3>Form opens WhatsApp with name and phone pre-filled.</td></tr>
</table>

## 🌐 Live on GitHub Pages

The production build is committed at the repo root and served from **GitHub Pages**:
**https://fenildigitech.github.io/ProTeam-Fitness/**

## 📁 Structure

```text
.
├── index.html / 404.html   # app entry (404 = SPA fallback)
├── assets/                 # compiled JS & CSS bundles
├── hero-bg.png, about-*.png, gallery-*.png, trainer-*.png
├── opengraph.jpg           # social share image
├── favicon.svg · robots.txt
└── proteam-fitness-hostinger.zip  # same build, ready for Hostinger
```

## 🚀 Deploy on Hostinger

1. hPanel → **File Manager** → upload the zip into `public_html/` and extract.
2. Add this `.htaccess` so refreshes don't 404:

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

> ℹ️ The GitHub Pages copy uses the `/ProTeam-Fitness/` base path; the zip uses `/` for a root domain.

---

<p align="center">
  <b>Made with ❤️ by <a href="https://github.com/FenilDigiTech">Fenil Patel</a></b><br/>
  <sub>Full-Stack Developer · AI Agents & Automation · Surat, India</sub><br/><br/>
  <a href="https://www.linkedin.com/in/fenilbp2301/"><img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:digitalfenilpatel@gmail.com"><img src="https://img.shields.io/badge/-Email-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/FenilDigiTech"><img src="https://img.shields.io/badge/-More%20Projects-181717?style=flat-square&logo=github&logoColor=white" /></a>
</p>
