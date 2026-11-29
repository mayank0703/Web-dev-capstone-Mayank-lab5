# 🌍 Wanderlust — Travel Agency Website

> A fully responsive, accessible travel agency landing page built with **HTML5** and **CSS3** only — using **CSS Grid**, **Flexbox**, CSS custom properties, and smooth animations.

---

## 📌 Project Information

| Field             | Details                                        |
|-------------------|------------------------------------------------|
| **Student Name**  | Mayank Bodwal                                  |
| **Roll Number**   | 2601730239                                     |
| **Course**        | B.Tech CSE (AI/ML) — Section F                 |
| **University**    | K.R. Mangalam University, Sohna, Gurugram, Haryana |
| **Instructor**    | Ansari Muddassir                               |
| **Assignment**    | Web Development I — Lab 5 (Capstone Project)   |
| **Project Theme** | Travel Agency Website (Topic 5)                |
| **GitHub Repo**   | [github.com/mayank0703/capstone-Mayank-lab5](https://github.com/mayank0703/capstone-Mayank-lab5) |

---

## 🖥️ Live Preview

Open `index.html` in any modern browser to view the website.

---

## 📂 File Structure

```
capstone-Mayank-lab5/
├── index.html              # Main HTML page (semantic HTML5)
├── style.css               # Complete stylesheet (CSS3)
├── images/
│   └── logo.svg            # SVG logo for Wanderlust brand
├── screenshot-desktop.png  # Desktop screenshot (optional)
├── screenshot-mobile.png   # Mobile screenshot (optional)
└── README.md               # This file
```

---

## ✨ Features

### Semantic HTML5
- Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, and `<blockquote>`
- **"Skip to main content"** accessibility link
- Accessible forms with `<label>`, `required`, and `placeholder` attributes

### CSS Layout
- **Flexbox** — Header navigation, footer layout, stats bar, review author cards
- **CSS Grid** — Destination cards (3-column), tour packages (2-column + sidebar), features (4-column), reviews (3-column), contact form, footer grid

### CSS Custom Properties (`:root` Variables)
- Color palette, fonts, spacing, border-radius, and transitions defined centrally
- Easy theme customization by changing variable values

### Responsive Design (3 Breakpoints)
| Breakpoint     | Layout Changes                                       |
|----------------|------------------------------------------------------|
| **Desktop** ≥1024px | Full multi-column grids, sticky sidebar            |
| **Tablet** ≤768px   | Stacked navigation (hamburger menu), single-column tours, stacked sidebar |
| **Mobile** ≤480px   | Single-column everything, smaller hero text, compact spacing |

### Animations & Transitions
- `@keyframes fadeSlideUp` — Hero content entrance animation
- `transition: all 0.25s ease` — Hover effects on all cards, buttons, and links
- Underline slide-in on nav links
- Translate + shadow lift on card hover
- Hamburger ↔ X icon transform on mobile

### Sections Included
1. **Header & Navigation** — Sticky navbar with logo, links, and CSS-only hamburger menu
2. **Hero Banner** — Full-viewport scenic background with overlay, heading, subtitle, and CTA button
3. **Popular Destinations** — 6 destination cards in a CSS Grid with badges and pricing
4. **Tour Packages** — Filter sidebar (visual) + 6 tour cards with pricing, duration, and "Book Now" CTA
5. **Why Choose Us** — 4 feature cards with inline SVG icons + stats bar
6. **Sample Itinerary** — 6-day Bali itinerary with a CSS timeline
7. **Customer Reviews** — 3 testimonial cards with star ratings and avatars
8. **Travel Inquiry Form** — Accessible form with text, email, tel, date, select, and textarea inputs
9. **Footer** — Brand info, quick links, contact details, SVG social icons, and copyright

---

## 🛠️ Technologies Used

| Technology   | Usage                                                     |
|--------------|-----------------------------------------------------------|
| **HTML5**    | Semantic markup, accessible forms, structure               |
| **CSS3**     | Flexbox, CSS Grid, custom properties, media queries, `@keyframes`, transitions |
| **SVG**      | Logo, inline social icons, feature icons (no external icon library) |

> ⚠️ **No JavaScript** was used in this project — all interactivity (hamburger menu, hover effects, focus states) is handled purely with CSS.

---

## 🚀 How to Run

1. Clone or download the repository:
   ```bash
   git clone https://github.com/mayank0703/capstone-Mayank-lab5.git
   ```
2. Open the project folder
3. Open `index.html` in a browser (Chrome, Firefox, Edge, Safari)

---

## 📱 Screenshots

### Desktop View
![Desktop Screenshot](screenshot-desktop.png)

### Mobile View
![Mobile Screenshot](screenshot-mobile.png)

---

## 👤 Author

**Mayank Bodwal**
- 📧 Email: mayankbodwal03@gmail.com
- 📱 Phone: +91 88513 02103
- 🐙 GitHub: [@mayank0703](https://github.com/mayank0703)

---

## 📜 License

This project is submitted as part of the **Web Development I Lab 5 (Capstone Project)** at **K.R. Mangalam University**. All rights reserved © 2026 Mayank Bodwal.
