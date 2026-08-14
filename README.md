# Mahisha Reddy — HR Portfolio Website

A modern, mobile-responsive glassmorphism portfolio built with vanilla
HTML, CSS, JavaScript, and the AOS (Animate On Scroll) library — designed
for a Human Resources professional.

## Structure
```
portfolio/
├── index.html              → all page content (edit text/fake data here)
├── assets/
│   ├── css/style.css        → design system (colors, layout, responsive rules)
│   ├── js/script.js         → navbar, offcanvas menu, counters, form, cursor glow
│   └── Mahisha_Reddy_Resume.pdf → placeholder resume (replace with the real one)
```

## What to customize before gifting/publishing
1. **Name, title, email, phone, location** — search `index.html` for
   "Mahisha Reddy", "mahisha.reddy.hr@gmail.com" and "+91 98765 43210".
2. **Stats** (`5+ years`, `250+ hires`, etc.) — in the `.hero-stats` block.
3. **About, Expertise, Experience, Initiatives, Testimonials** — all
   sample/fake HR content (talent acquisition, engagement, D&I, etc.),
   ready to swap with her real details.
4. **Social links** (`#` placeholders) — update `href` in the navbar
   offcanvas and contact section.
5. **Resume PDF** — replace `assets/Mahisha_Reddy_Resume.pdf` with the
   real file (keep the same filename, or update the `href` in the hero
   "Résumé" button).
6. **Contact form** — currently front-end only (shows a thank-you message).
   Connect it to a service like Formspree, EmailJS, or your own backend
   to actually receive messages.

## Features
- Glassmorphism UI with a plum/rose-gold/lavender palette
- AOS scroll animations throughout
- Fully responsive: desktop nav collapses into a 3-line hamburger that
  opens a right-side offcanvas menu on tablet/mobile
- Animated stat counters, animated skill bars
- Sticky navbar that condenses on scroll with active-link highlighting
- Floating glass cards, ambient gradient orbs, custom cursor glow (desktop)

## Running it
Just open `index.html` in a browser — no build step needed. For best
results (and so the fonts/AOS CDN load correctly), serve it locally, e.g.:
```
npx serve .
```
