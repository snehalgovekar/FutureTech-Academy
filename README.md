# FutureTech Academy Website

A complete, responsive educational institute website built exclusively with **HTML5** and **CSS3** across 8 progressive web development assignments.

## Project Overview

FutureTech Academy is a single-page responsive website showcasing an educational technology institute. It integrates semantic HTML5 markup, CSS Flexbox, CSS Grid, HTML5 form validation, and responsive media queries without using JavaScript or any external UI frameworks.

## Features & Sections Included

- **Navigation Bar:** Sticky header with academy logo, brand title, smooth-scrolling section links, a Login button, and a CSS-only collapsible mobile menu.
- **Hero Section:** Headline, academy introduction, primary call-to-action buttons (`Explore Courses` and `Join Now`), key metrics, and a banner visual.
- **About Us, Mission & Vision:** Flexbox two-column layout with mentoring imagery, a "Why Choose Us?" benefits list, and separate Mission and Vision cards.
- **Features Section:** Four interactive feature cards (`Expert Trainers`, `Practical Learning`, `Placement Support`, and `Certification`).
- **Courses Section:** Six popular course cards (`Full Stack Development`, `Data Science`, `Python Programming`, `Java Development`, `UI/UX Design`, and `Artificial Intelligence`) arranged using a responsive CSS Grid (3 columns on desktop, 2 on tablet, 1 on mobile).
- **Student Registration Form:** Frontend-only registration form with accessible `<label>` bindings, HTML5 validation attributes (`required`, `minlength`, `maxlength`, `pattern`, `accept`), focus states, and Submit/Reset buttons.
- **Testimonials, Contact & Footer:** Three student testimonials, structured academy contact details, and a multi-column footer with quick links and copyright information.

## Folder Structure

```text
FutureTech-Academy/
├── index.html
├── README.md
├── css/
│   └── style.css
└── images/
    ├── logo.png
    ├── banner.jpg
    ├── about.jpg
    └── courses/
        ├── fullstack.jpg
        ├── datascience.jpg
        ├── python.jpg
        ├── java.jpg
        ├── uiux.jpg
        └── ai.jpg
```

## How to Open the Website

1. Clone or download this repository:
   ```bash
   git clone https://github.com/snehalgovekar/FutureTech-Academy.git
   cd FutureTech-Academy
   ```
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari) by double-clicking it, **or** serve it locally with a simple HTTP server:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser.

## Responsive Testing

Tested across all required viewport widths with zero unwanted horizontal scrolling:
- **Mobile:** `375px`, `425px`
- **Tablet:** `768px`
- **Desktop:** `1024px`, `1440px`
