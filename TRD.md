# Technical Requirements Document (TRD)

**Project:** Amazon Homepage Clone
**Author:** Your Name
**Date:** December 2026
**Live demo:** https://amazon-clone-dt7n.onrender.com

## 1. Summary

A static, single-page website built with plain HTML and CSS. There is no backend, no database and no build step.

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (Flexbox) |
| Icons | Font Awesome 7.3.1 (loaded from cdnjs) |
| Version control | Git and GitHub |
| Hosting | Render (Static Site) |

## 3. Architecture

A static site: the browser requests `index.html`, which loads `style.css`, the images and the Font Awesome stylesheet. No server-side processing is involved.

```
Browser -> Render (static files) -> index.html + style.css + images
        -> cdnjs (Font Awesome icons)
```

## 4. File Structure

```
amazon-clone/
├── index.html        # page structure
├── style.css         # all styles
├── amazon_logo.png   # logo (navbar and footer)
├── hero_image.jpg    # hero banner background
├── box1_image.jpg    # category images 1 to 8
│   ...
└── box8_image.jpg
```

## 5. Page Structure (HTML)

| Section | Main elements |
|---|---|
| Header | `.navbar` (logo, address, search, sign-in, returns, cart) and `.panel` |
| Hero | `.hero-section` containing `.hero-message` |
| Shop | `.shop-section` containing 8 `.box` elements |
| Footer | `.foot-panel1` to `.foot-panel4` |

Each box follows the same structure:

```html
<div class="box">
  <div class="box-content">
    <h1>Title</h1>
    <div class="box-img" style="background-image: url('box1_image.jpg');"></div>
    <p>see more</p>
  </div>
</div>
```

## 6. Styling Approach (CSS)

- **Reset:** `*` rule removes default margin and sets `box-sizing: border-box`.
- **Layout:** Flexbox is used throughout (`display: flex`, `justify-content`, `align-items`).
- **Shop grid:** `.shop-section` uses `flex-wrap: wrap`, and each `.box` has `width: 23%`, so four boxes fit per row and the rest wrap to the next row.
- **Hover effects:** `.border` items get a transparent border that turns white on hover, so the layout does not shift.
- **Colours:**

| Use | Colour |
|---|---|
| Navbar | `#0f1111` |
| Panel | `#222f3d` |
| Search button | `#febd68` |
| Shop background | `#e2e7e6` |
| Link text | `#007185` |

- **Images:** set as CSS backgrounds with `background-size: cover`.

## 7. Browser Support

Current versions of Chrome, Edge, Firefox and Safari. No support planned for Internet Explorer.

## 8. Deployment

1. Push the project to a GitHub repository (`main` branch).
2. In Render, create a **Static Site** and connect the repository.
3. Settings: Build Command empty, Publish Directory `.`
4. Render redeploys automatically on every push to `main`.

## 9. Known Limitations

- Not responsive: the layout is designed for desktop screens.
- The search box, cart and links are visual only (no JavaScript).
- Several links have no `href` yet.
- File names are case-sensitive on the server, so `box1_image.jpg` and `Box1_image.jpg` are different files.

## 10. Testing Checklist

- [ ] All images load on the live site.
- [ ] 4 boxes per row, 2 rows.
- [ ] Hover effects work on navbar items and the search bar.
- [ ] Font Awesome icons appear.
- [ ] No errors in the browser console (F12).
- [ ] Page looks correct after a hard refresh (Ctrl + F5).

## 11. Future Technical Work

- Add `@media` queries for tablets and phones.
- Add JavaScript for search, "back to top" and a hero slider.
- Add `href` values and `alt` text for accessibility.
- Move the repeated inline image styles into CSS classes.
