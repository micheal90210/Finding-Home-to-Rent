# Learning Documentation - NaijaRentals Project

## Date: January 7, 2026

---

## Project Overview

This document captures key learnings from building a Nigerian rental housing platform landing page using only HTML5 and vanilla CSS3.

---

## What Improved in My Thinking

## 0. HTML structure

**Before:** I dont use <link rel="preconnect"/> which helps to improve performance by establishing connections to critical resources early.

**After:** I use <link rel="preconnect"/> which helps me to improve the performance of my website by establishing connections to critical resources early.

**Key Insight:** Preconnects improve performance by establishing connections to critical resources early.

----

<h1 class="hero-title">Find Your Perfect<br /><span class="text-gradient">Home in Nigeria</span></h1>

**Key Insight:** The <br /> tag is used to create a line break in HTML, and also <span> tag is used to inside the <h1> tag to apply different color to the text.

-----

<div class="stat-divider"></div> 

**Key Insight:** The <div class="stat-divider"></div> is used to create a divider between the stats and is something i have not explored befor. 

-----
<svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none"stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10" /><path d="m9 12 2 2 4-4" /></svg>

**Key Insight:** The <svg> tag is used to create an icon in HTML, which can easily be done by using google icons, as this is too much code. 





### 1. Mobile-First Mindset

**Before:** Tended to design for desktop first, then adapt for mobile.

**After:** Started with the smallest viewport and progressively enhanced:
```css
/* Mobile base (default) */
.property-grid {
  grid-template-columns: 1fr;
}

/* Tablet enhancement */
@media (min-width: 640px) {
  .property-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop enhancement */
@media (min-width: 1024px) {
  .property-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

**Key Insight:** Mobile-first CSS is smaller and more performant because base styles are simple, and complexity is added only when needed.

---

### 2. CSS Custom Properties Strategy

**Before:** Used variables randomly or not at all.

**After:** Created a systematic design token approach:

```css
:root {
  /* Spacing scale - consistent multipliers */
  --spacing-1: 0.25rem;  /* 4px */
  --spacing-2: 0.5rem;   /* 8px */
  --spacing-4: 1rem;     /* 16px */
  --spacing-8: 2rem;     /* 32px */
  
  /* Typography scale - modular */
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
}
```

**Key Insight:** Variables should follow a naming convention and scale. This makes the design system predictable and maintainable.

---

### 3. Semantic HTML Matters

**Before:** Used divs for everything.

**After:** Each element has semantic meaning:

| Element | Purpose |
|---------|---------|
| `<header>` | Site header/navigation |
| `<nav>` | Navigation links |
| `<main>` | Primary content (implied) |
| `<section>` | Thematic content grouping |
| `<article>` | Self-contained content (property cards) |
| `<footer>` | Site footer |

**Key Insight:** Semantic HTML improves accessibility, SEO, and code readability without any CSS changes.

---

## What Improved in My Design Decisions

### 1. Color System Organization

**Learning:** Colors should be organized by function, not just hue:

```css
/* Semantic naming */
--color-primary: hsl(145, 63%, 32%);      /* Brand green */
--color-background: var(--color-white);    /* Page background */
--color-foreground: var(--color-gray-900); /* Text color */
--color-muted: var(--color-gray-500);      /* Secondary text */
--color-border: var(--color-gray-200);     /* Dividers */
```

**Key Insight:** Using HSL makes it easy to create color variations by adjusting lightness while keeping hue consistent.

---

### 2. Visual Hierarchy Through Scale

**Learning:** Create clear hierarchy using consistent scales:

**Typography Scale:**
- Hero title: 3.75rem (60px)
- Section title: 1.875rem (30px)  
- Card title: 1.125rem (18px)
- Body text: 1rem (16px)

**Spacing Rhythm:**
- Section padding: 5rem vertical
- Card padding: 1.25rem
- Element gaps: 1rem

**Key Insight:** Consistent scales create visual rhythm that guides the eye naturally.

---

### 3. Depth and Elevation

**Learning:** Use shadows and overlays to create depth:

```css
/* Layered shadows for cards */
--shadow-card: 0 4px 20px rgba(0, 0, 0, 0.08);
--shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1);

/* Glass-morphism for overlays */
background: rgba(255, 255, 255, 0.1);
backdrop-filter: blur(20px); 
```

**Key Insight:** Subtle shadows and blur effects create a sense of depth without being overwhelming. As is something i have not used befor. 

---

## 🛠 What Improved in My Coding Decisions

### 1. BEM-like Naming Convention

**Learning:** Adopted consistent class naming:

```css
/* Block */
.property-card { }

/* Element */
.property-card .property-image { }
.property-card .property-title { }

/* Modifier (if needed) */
.property-card--featured { }
```

**Key Insight:** Predictable naming makes CSS more maintainable and reduces specificity issues.

---

### 2. CSS Grid vs Flexbox Decision Making

**Learning:** Choose layout method based on use case:

| Use Case | Method | Why |
|----------|--------|-----|
| Property grid | CSS Grid | 2D layout, equal columns |
| Navigation | Flexbox | 1D layout, flexible spacing |
| Card content | Flexbox | Simple stacking |
| Footer columns | CSS Grid | Multiple equal columns |

**Key Insight:** Grid for 2D layouts where both rows and columns matter; Flexbox for 1D layouts along a single axis.

---

### 3. Transition Consistency

**Learning:** Centralized transition values:

```css
--transition-fast: 150ms ease;   /* Micro-interactions */
--transition-base: 200ms ease;   /* Standard hovers */
--transition-slow: 300ms ease;   /* Card animations */
```

**Key Insight:** Consistent timing creates a cohesive feel across the entire interface.

---

## Best Practices Adopted

### Accessibility
- [x] Semantic HTML elements
- [x] Alt text on all images
- [x] Aria-labels on icon buttons
- [x] Sufficient color contrast
- [ ] Skip links (identified for improvement)
- [ ] Focus states (identified for improvement)

### Performance
- [x] Lazy loading images
- [x] Font preconnect hints
- [x] No JavaScript dependencies
- [x] CSS custom properties for theming
- [ ] Image srcset for responsive images

### Maintainability
- [x] CSS variables for all values
- [x] Well-commented CSS
- [x] Logical file organization
- [x] Consistent naming conventions

---

## Key Takeaways

1. **Start simple, enhance progressively** - Mobile-first isn't just a buzzword; it produces cleaner code.

2. **Design tokens save time** - Setting up a proper variable system upfront pays dividends in consistency.

3. **Semantic HTML is free accessibility** - No extra effort, significant benefits.

4. **Vanilla CSS is powerful** - Modern CSS (Grid, Flexbox, Custom Properties) handles most needs without frameworks.

5. **Details matter** - Consistent spacing, shadows, and transitions create professional polish.

---

## Resources Used

- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [HSL Color Picker](https://hslpicker.com/)
- [Plus Jakarta Sans Font](https://fonts.google.com/specimen/Plus+Jakarta+Sans)

