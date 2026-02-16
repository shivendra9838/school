# 🎨 Excellence School - Design Style Guide

## 📋 Overview

This style guide defines the visual design standards for Excellence School website, ensuring consistency, professionalism, and institutional appeal across all digital touchpoints.

---

## 🎨 Color Palette

### Primary Colors
```css
/* Navy Blue - Primary Brand Color */
--navy-blue: #1e3a8a;
--navy-blue-light: #3b82f6;
--navy-blue-dark: #1e40af;

/* Royal Blue - Alternative Primary */
--royal-blue: #2563eb;
--royal-blue-light: #3b82f6;
--royal-blue-dark: #1d4ed8;
```

### Secondary Colors
```css
/* Gold - Premium Accent */
--gold: #fbbf24;
--gold-light: #fde68a;
--gold-dark: #f59e0b;

/* White - Clean Background */
--white: #ffffff;
--white-off: #f9fafb;
--gray-light: #f3f4f6;
```

### Accent Colors
```css
/* Sky Blue - Soft Accent */
--sky-blue: #0ea5e9;
--sky-blue-light: #38bdf8;
--sky-blue-dark: #0284c7;

/* Orange - Call-to-Action */
--orange: #f97316;
--orange-light: #fb923c;
--orange-dark: #ea580c;
```

### Neutral Colors
```css
/* Gray Scale */
--gray-50: #f9fafb;
--gray-100: #f3f4f6;
--gray-200: #e5e7eb;
--gray-300: #d1d5db;
--gray-400: #9ca3af;
--gray-500: #6b7280;
--gray-600: #4b5563;
--gray-700: #374151;
--gray-800: #1f2937;
--gray-900: #111827;
```

### Color Usage Guidelines
- **Primary Colors**: Navigation, headers, important CTAs
- **Secondary Colors**: Backgrounds, subtle highlights
- **Accent Colors**: Buttons, highlights, interactive elements
- **Neutral Colors**: Text, borders, backgrounds

---

## 🔤 Typography

### Font Family Stack
```css
/* Headings */
--font-heading: 'Poppins', 'Montserrat', sans-serif;

/* Body Text */
--font-body: 'Open Sans', 'Roboto', sans-serif;

/* Monospace (for code/data) */
--font-mono: 'Fira Code', 'Courier New', monospace;
```

### Typography Scale
```css
/* Heading Sizes */
--text-4xl: 2.25rem;    /* 36px - Main Page Headers */
--text-3xl: 1.875rem;   /* 30px - Section Headers */
--text-2xl: 1.5rem;     /* 24px - Card Titles */
--text-xl: 1.25rem;     /* 20px - Subheadings */
--text-lg: 1.125rem;    /* 18px - Large Body */
--text-base: 1rem;      /* 16px - Base Body */
--text-sm: 0.875rem;    /* 14px - Small Text */
--text-xs: 0.75rem;     /* 12px - Caption Text */
```

### Font Weights
```css
--font-light: 300;
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
--font-extrabold: 800;
```

### Typography Rules
- **Headings**: Use Poppins/Montserrat with semibold/bold weights
- **Body Text**: Use Open Sans/Roboto with normal/medium weights
- **Contrast**: Maintain minimum 4.5:1 contrast ratio for accessibility
- **Hierarchy**: Clear visual hierarchy through size and weight variations

---

## 🎯 UI Components & Feel

### Design Principles
1. **Institutional**: Professional, trustworthy, academic appearance
2. **Clean Spacing**: Generous white space, breathable layouts
3. **Soft Shadows**: Subtle depth without overwhelming
4. **Rounded Cards**: Modern, approachable card designs

### Spacing System
```css
/* Spacing Scale */
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-5: 1.25rem;   /* 20px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */
--space-20: 5rem;     /* 80px */
```

### Shadow System
```css
/* Soft Shadows */
--shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
--shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
--shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
```

### Border Radius
```css
/* Rounded Elements */
--radius-sm: 0.25rem;   /* 4px - Small elements */
--radius-md: 0.375rem;  /* 6px - Buttons, inputs */
--radius-lg: 0.5rem;    /* 8px - Cards */
--radius-xl: 0.75rem;   /* 12px - Large cards */
--radius-2xl: 1rem;     /* 16px - Special elements */
--radius-full: 9999px;  /* Pills, circles */
```

---

## 🧩 Component Library

### Buttons
```css
/* Primary Button */
.btn-primary {
    background: var(--royal-blue);
    color: var(--white);
    padding: var(--space-3) var(--space-6);
    border-radius: var(--radius-md);
    font-weight: var(--font-semibold);
    box-shadow: var(--shadow-md);
    transition: all 0.3s ease;
}

.btn-primary:hover {
    background: var(--royal-blue-dark);
    transform: translateY(-2px);
    box-shadow: var(--shadow-lg);
}

/* Secondary Button */
.btn-secondary {
    background: var(--gold);
    color: var(--gray-800);
    padding: var(--space-3) var(--space-6);
    border-radius: var(--radius-md);
    font-weight: var(--font-semibold);
    box-shadow: var(--shadow-md);
}

/* CTA Button */
.btn-cta {
    background: var(--orange);
    color: var(--white);
    padding: var(--space-4) var(--space-8);
    border-radius: var(--radius-lg);
    font-weight: var(--font-bold);
    box-shadow: var(--shadow-lg);
}
```

### Cards
```css
.card {
    background: var(--white);
    border-radius: var(--radius-lg);
    padding: var(--space-6);
    box-shadow: var(--shadow-md);
    transition: all 0.3s ease;
}

.card:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow-xl);
}

.card-header {
    border-bottom: 1px solid var(--gray-200);
    padding-bottom: var(--space-4);
    margin-bottom: var(--space-4);
}
```

### Navigation
```css
.nav-header {
    background: var(--white);
    box-shadow: var(--shadow-md);
    position: sticky;
    top: 0;
    z-index: 50;
}

.nav-link {
    color: var(--gray-600);
    font-weight: var(--font-medium);
    padding: var(--space-2) var(--space-4);
    border-radius: var(--radius-md);
    transition: all 0.3s ease;
}

.nav-link:hover {
    color: var(--royal-blue);
    background: var(--gray-50);
}

.nav-link.active {
    color: var(--royal-blue);
    background: var(--blue-50);
}
```

---

## 📱 Responsive Design

### Breakpoints
```css
/* Mobile First Approach */
--breakpoint-sm: 640px;   /* Small screens */
--breakpoint-md: 768px;   /* Tablets */
--breakpoint-lg: 1024px;  /* Laptops */
--breakpoint-xl: 1280px;  /* Desktops */
--breakpoint-2xl: 1536px; /* Large screens */
```

### Container System
```css
.container {
    width: 100%;
    margin: 0 auto;
    padding: 0 var(--space-4);
}

@media (min-width: 640px) { .container { max-width: 640px; } }
@media (min-width: 768px) { .container { max-width: 768px; } }
@media (min-width: 1024px) { .container { max-width: 1024px; } }
@media (min-width: 1280px) { .container { max-width: 1280px; } }
```

---

## 🎭 Animation & Transitions

### Transition Timing
```css
/* Standard Transitions */
--transition-fast: 0.15s ease;
--transition-normal: 0.3s ease;
--transition-slow: 0.5s ease;
```

### Hover Effects
```css
.hover-lift:hover {
    transform: translateY(-2px);
    box-shadow: var(--shadow-lg);
}

.hover-scale:hover {
    transform: scale(1.05);
}

.hover-glow:hover {
    box-shadow: 0 0 20px rgba(37, 99, 235, 0.3);
}
```

---

## ♿ Accessibility Guidelines

### Color Contrast
- **Text**: Minimum 4.5:1 contrast ratio
- **Large Text**: Minimum 3:1 contrast ratio
- **Interactive Elements**: Clear visual feedback

### Focus States
```css
.focus-visible:focus {
    outline: 2px solid var(--royal-blue);
    outline-offset: 2px;
}
```

### Screen Reader Support
- Semantic HTML5 elements
- Proper heading hierarchy
- Alt text for images
- ARIA labels where needed

---

## 🖼️ Image & Icon Guidelines

### Image Ratios
- **Hero Images**: 16:9 or 21:9
- **Card Images**: 4:3 or 1:1
- **Profile Pictures**: 1:1 (circular)
- **Thumbnails**: 16:9

### Icon Usage
- **Consistent Style**: Font Awesome or similar icon set
- **Size**: 16px, 20px, 24px, 32px standard sizes
- **Color**: Follow color palette guidelines

---

## 📄 Page Layout Templates

### Standard Page Structure
```html
<header class="nav-header">
    <!-- Navigation -->
</header>

<main class="main-content">
    <section class="page-header">
        <!-- Page title and breadcrumb -->
    </section>
    
    <section class="page-content">
        <!-- Main content area -->
    </section>
</main>

<footer class="site-footer">
    <!-- Footer content -->
</footer>
```

### Content Spacing
- **Section Padding**: var(--space-20) (80px)
- **Card Spacing**: var(--space-6) (24px)
- **Text Line Height**: 1.6 for body text
- **Heading Spacing**: var(--space-4) (16px) below

---

## 🚀 Implementation Notes

### CSS Custom Properties
All design tokens are defined as CSS custom properties for easy maintenance and theme switching.

### Component Naming
Use BEM methodology for CSS class naming:
- `.block__element--modifier`

### Performance
- Optimize images for web
- Use efficient CSS selectors
- Minimize HTTP requests
- Implement lazy loading for images

---

## 📋 Checklist

### Before Launch
- [ ] Color contrast meets WCAG standards
- [ ] All interactive elements have hover/focus states
- [ ] Typography is consistent across pages
- [ ] Responsive design works on all breakpoints
- [ ] Loading states are implemented
- [ ] Error states are designed
- [ ] Cross-browser compatibility tested

### Maintenance
- [ ] Design tokens documented
- [ ] Component library created
- [ ] Style guide version controlled
- [ ] Regular design audits scheduled

---

## 🎯 Brand Voice

### Tone
- **Professional**: Academic and institutional
- **Welcoming**: Friendly and approachable
- **Authoritative**: Knowledgeable and trustworthy
- **Inspiring**: Motivational and aspirational

### Language Guidelines
- Use clear, simple language
- Avoid jargon where possible
- Maintain consistent terminology
- Use active voice
- Keep sentences concise

---

*This style guide is a living document and should be updated as the brand evolves.*
