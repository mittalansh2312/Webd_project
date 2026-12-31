# YouTube Home Page Clone (1st Year Web Designing Project - 25VA151)

A 1st-year **HTML5 & CSS3** project built around the concepts covered in the **Web Designing (25VA151)** Lab Manual (Experiments 1–10).

## Project Structure

```text
project of webd/
├── index.html       # Main webpage structure (HTML5, no inline SVG/path)
├── style.css        # Styling (Flexbox, Grid, box-shadow, border-radius, hover, media queries)
├── README.md        # Lab concepts mapped to the project
└── images/          # Local video thumbnails (thumb1.svg - thumb8.svg)
```

## Lab Manual Concepts Applied

- **Experiment 1 (Text Formatting & Lists):** Headings (`<h2>`, `<h3>`), `<p>`, `<b>`, `<i>`, `<u>`, HTML entities (`&copy;`, `&bull;`, `&amp;`), and unordered lists (`<ul>`, `<li>`) in the sidebar.
- **Experiment 2 (Hyperlinks, Navigation & Embedded YouTube Video):** `<nav>` structure, real playable YouTube `<a href="..." target="_blank">` links on every video card, `<img>` thumbnails, and an embedded YouTube `<iframe>` player.
- **Experiment 4 & 5 (Forms & Attributes):** Search `<form>` with `method="get"`, `<input type="text" placeholder="..." required>`, and submit `<button>`.
- **Experiment 6 (CSS Box Model & Styling):** Colors, fonts, `margin`, `padding`, `border`, `border-radius`, and `box-shadow`.
- **Experiment 7 (CSS Display Properties):** `display: block` on sidebar links and `display: inline-block` on category chips.
- **Experiment 8 (Flexbox):** `display: flex`, `justify-content`, `align-items`, and `flex-direction` for the navbar, featured video box, and video card details.
- **Experiment 9 (Responsive Grid & Breakpoints):**
  - Desktop: **4 columns** (`repeat(4, 1fr)`)
  - Tablet (`<= 1024px`): **2 columns** (`repeat(2, 1fr)`)
  - Mobile (`<= 600px`): **1 column** (`1fr`)
- **Experiment 10 & Extended (Responsive Navbar + Checkbox Hack):** Hidden `<input type="checkbox">` + `<label>&#9776;</label>` with `:checked` selector to toggle the sidebar menu on screens `<= 768px` using pure HTML & CSS.

## How to Run

Open `index.html` in any web browser (Chrome, Edge, Firefox) or use **Live Server** in VS Code.
