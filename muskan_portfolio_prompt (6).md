# Prompt: Boutique Portfolio Website for Muskan Roy

Build a **stunning, single-file boutique portfolio website** (`index.html`) using only **HTML, CSS, and JavaScript** — no frameworks, no external JS libraries (Google Fonts via `<link>` is allowed).

---

## 🎨 Aesthetic Direction

Go for a **luxury editorial boutique** feel — think high-fashion magazine meets intimate personal brand. The vibe should be:
- **Clean and minimal** but rich with personality
- Soft warm neutrals (cream, blush, champagne, dusty rose) with one bold accent (deep burgundy or noir black)
- Elegant serif display font (e.g., *Playfair Display* or *Cormorant Garamond*) paired with a refined sans-serif body font (e.g., *Jost* or *DM Sans*)
- Generous whitespace, asymmetric section layouts, subtle hover animations
- Thin decorative lines, delicate ornaments, editorial typography scale
- Grain texture overlay on hero section for depth
- Smooth scroll, staggered entrance animations using CSS `@keyframes`

---

## 👤 Personal Info (Hard-code all of this)

- **Name:** Muskan Roy
- **Role/Tagline:** Boutique Curator & Creative Stylist *(or similar — use your judgment)*
- **Email:** muskanroy98833532@gmail.com
- **Phone:** 9064045332
- **GitHub:** *(paste your GitHub URL here before using this prompt)*
- **Boutique Project Link:** *(paste your boutique/project URL here before using this prompt)*

---

## 📄 Page Sections

### 1. Hero / Landing
- Full viewport height
- Large editorial display of "Muskan Roy" with a stylish subtitle line (e.g., *Boutique · Curation · Style*)
- Subtle animated background (CSS grain texture + soft radial gradient)
- Smooth animated entrance: name fades/slides in with stagger effect
- Scroll-down indicator (animated arrow or dot)

### 2. About
- Two-column layout: left side is a decorative image placeholder (use CSS art — an elegant abstract shape, no `<img>` needed unless you use a placeholder URL), right side is the text
- Short, elegant bio: "Muskan Roy is the founder of [Boutique Name] — a curated fashion space where style meets intention. Every piece is handpicked, every detail considered."
- Include a thin horizontal rule ornament

### 3. Boutique / Projects (CRUD Section)
This is the centrepiece. Build a **fully functional CRUD interface** for boutique collections/items:

**Display:**
- Cards in a clean masonry-style or equal-height grid (2–3 columns)
- Each card shows: Item Name, Category tag (e.g., "Tops", "Accessories"), short Description, a Link field, and action buttons (Edit / Delete)
- Prepopulate with 3 sample boutique items on load (stored in `localStorage`)

**Create:**
- A minimal inline form or slide-in panel (no page reload) with fields: Item Name, Category, Description, Link URL
- "Add Item" button styled as an elegant CTA
- On submit: validates fields, adds card to grid, saves to `localStorage`

**Read:**
- On page load, reads from `localStorage` and renders all saved items
- If no items exist, renders the 3 default sample items and saves them

**Update:**
- Clicking "Edit" on a card populates the form/panel with existing data
- Save updates the card in place and syncs to `localStorage`

**Delete:**
- Clicking "Delete" shows a minimal inline confirmation ("Remove this item?  Yes / Cancel")
- On confirm: removes card with a fade-out animation and updates `localStorage`

### 4. Contact
- Clean, minimal contact block — not a full-page form
- Show: email (clickable `mailto:` link), phone (clickable `tel:` link), GitHub icon link, boutique project link
- Icons: use inline SVGs (no icon library needed — include simple SVGs for mail, phone, GitHub, external link)
- Subtle hover underline animation on each contact item

### 5. Footer
- Single line: `© 2025 Muskan Roy · Boutique` centered, in small refined caps
- Thin top border line

---

## ⚙️ Technical Requirements

- **Single file:** Everything in one `index.html` — CSS in `<style>`, JS in `<script>`
- **No frameworks** (no React, Vue, Bootstrap, Tailwind)
- **Google Fonts** allowed via `<link>` in `<head>`
- **localStorage** for CRUD persistence across page refreshes
- **Smooth scroll** behaviour (`scroll-behavior: smooth`)
- **Responsive:** Works on mobile (375px) and desktop (1280px+). Mobile: single column, hamburger nav or hidden nav
- **Accessible:** Semantic HTML5 tags (`<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), `aria-label` on interactive elements, sufficient colour contrast
- **No console errors**

---

## 🧭 Navigation

- Fixed top navbar: Logo/Name left, nav links right (About, Boutique, Contact)
- On mobile: collapses to a hamburger icon that toggles a full-width dropdown menu
- Navbar becomes slightly opaque/blurred on scroll (CSS `backdrop-filter`)
- Active section highlighting via scroll listener (JS `IntersectionObserver`)

---

## ✨ Animation & Interaction Details

- Hero text: staggered `fadeInUp` on page load
- Section entrance: `IntersectionObserver` triggers `fadeIn` as sections scroll into view
- Cards: `scale(1.02)` + subtle shadow on hover
- Buttons: elegant fill-in hover transition (outline → filled)
- Form panel: slides in from right (CSS `transform: translateX`) when Add/Edit is triggered
- Delete confirmation: appears inline below the card buttons, no `alert()` or `confirm()`
- All transitions: `ease` or `cubic-bezier`, 200–400ms — never jarring

---

## 📦 Sample Data to Preload

```json
[
  {
    "id": 1,
    "name": "Ivory Linen Blouse",
    "category": "Tops",
    "description": "A breezy, hand-finished linen blouse in soft ivory — minimal and effortless.",
    "link": ""
  },
  {
    "id": 2,
    "name": "Terracotta Tote",
    "category": "Accessories",
    "description": "Handcrafted leather tote in warm terracotta. Spacious, structured, timeless.",
    "link": ""
  },
  {
    "id": 3,
    "name": "Dusk Midi Skirt",
    "category": "Bottoms",
    "description": "Flowing midi skirt in dusty mauve. Pairs with everything, forgettable with nothing.",
    "link": ""
  }
]
```

---

## 🔚 Final Note

Before using this prompt, **fill in the two placeholders**:
1. `*(paste your GitHub URL here)*` → e.g., `https://github.com/muskanroy`
2. `*(paste your boutique/project URL here)*` → e.g., `https://muskansboutique.in`

Then paste the entire prompt into a new Claude conversation and say:
> **"Build this exactly as described. Output a single index.html file."**
