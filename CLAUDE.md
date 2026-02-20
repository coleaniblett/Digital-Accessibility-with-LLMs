# CLAUDE.md — P5: Automating Digital Accessibility — Team Website

## Project Overview

Build a static GitHub Pages team website for **"P5: Automating Digital Accessibility"**, a Computing for Good (C4G) course project at Georgia Tech. The site is a public-facing project page for stakeholders including professors, TAs, peers, and the partner organization (Vision Aid).

---

## Site Structure

Create the following files:

```
index.html        ← Main team/project page (this is what Lighthouse will score)
styles.css        ← All styles
```

Keep everything in two files (HTML + CSS). No JavaScript frameworks. No build tools. Pure HTML5 + CSS3 only, so it works out-of-the-box on GitHub Pages.

---

## Required Content (Assignment Spec)

The home page (`index.html`) **must** include all of the following:

### 1. Project Description
> We are partnering with the **Vision Aid Digital Accessibility Testing Team** to build LLM-powered tools that automate digital accessibility analysis and remediation. Our system analyzes webpage source code, identifies WCAG compliance issues, and generates structured reports with proposed fixes. A secondary tool will use these reports to automate code-level accessibility corrections.

### 2. Team Members and Planned Roles
List all five members. Since formal roles are TBD, use placeholder descriptors:

| Name | Role |
|---|---|
| Annika Hildebrandt | Team Member |
| Andrew Yin | Team Member |
| Cole Niblett | Team Member |
| Nicholas Fulton | Team Member |
| Mariana Mendez | Team Member |

### 3. Overall Project Goal
> Reduce the time required to produce digital accessibility reports from hours to minutes using large language models, and automate the application of accessibility fixes to front-end code — making the web more accessible for people with visual impairments.

### 4. Lighthouse Scores Section
Include a clearly labeled section titled **"Lighthouse Scores"** with a table or list for the four Lighthouse categories. Use placeholder text that the team will fill in after running Lighthouse:

- Performance: `[score]`
- Accessibility: `[score]`
- Best Practices: `[score]`
- SEO: `[score]`

Add a small note: *"Scores measured via Chrome DevTools Lighthouse on the home page."*

### 5. Partner Organization Link
Include a visible link to Vision Aid Digital Accessibility Testing: https://dat.visionaid.org/

### 6. Deliverables Section
Briefly list the main deliverables:
1. Accessibility Report Generator — analyze static webpage code for WCAG issues
2. Automated Webpage Editor — generate code fixes for identified accessibility issues
3. Chrome Browser Extension *(stretch goal)* — apply fixes in-browser for end users

---

## Design Direction

**Aesthetic**: Clean, editorial, mission-driven. This is a project about accessibility — the site itself should embody that with exceptional clarity, generous whitespace, and strong typographic hierarchy. Think: a research lab meets a civic tech nonprofit. Professional but not corporate. Serious but approachable.

**Color Palette**:
- Background: off-white `#F9F8F5`
- Primary text: near-black `#1A1A1A`
- Accent: deep teal `#0D7377` (or similar — avoid purple gradients)
- Secondary accent: warm amber `#E8A838` for highlights
- Card/surface: white `#FFFFFF` with subtle shadows

**Typography**:
- Display/headings: `DM Serif Display` (Google Font) — gives editorial gravitas
- Body: `DM Sans` (Google Font) — clean, highly readable, pairs well
- Import both from Google Fonts

**Layout**:
- Full-width hero section with project name, one-sentence description, and partner name
- Sticky top navbar with: `About | Team | Deliverables | Lighthouse`
- Section-based single-page layout with smooth anchor scrolling
- Team member cards in a responsive CSS Grid (2 columns on tablet, 3 on desktop)
- Deliverables as a clean numbered list with subtle left-border accent
- Lighthouse scores in a 2×2 grid of score cards

**Responsive**: Must be fully responsive. Use CSS Grid and Flexbox. Test at 375px (mobile), 768px (tablet), 1280px (desktop). No horizontal scroll at any breakpoint.

**Animations**: Subtle only — a gentle fade-in on page load for the hero. No distracting animations. Accessibility is the project's mission; don't undermine it.

---

## Accessibility Requirements (Critical — This Is the Project's Core Mission)

The site must score **100 on Lighthouse Accessibility**. Strictly follow these rules:

- All images must have descriptive `alt` attributes
- All form elements (if any) must have associated `<label>` elements
- Color contrast must meet WCAG AA minimum (4.5:1 for normal text, 3:1 for large text)
- Logical heading hierarchy: one `<h1>`, then `<h2>` per section, `<h3>` for sub-items
- Semantic HTML throughout: use `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<header>`
- Skip-to-main-content link as the very first focusable element in `<body>`
- All interactive elements keyboard-navigable with visible focus styles
- `lang="en"` on `<html>`
- Meaningful `<title>` and `<meta name="description">`
- `<meta name="viewport" content="width=device-width, initial-scale=1">`
- No positive `tabindex` values
- ARIA landmarks only where native semantics are insufficient

---

## Performance Requirements (Target 95+ Lighthouse Performance)

- No JavaScript unless absolutely necessary (and none is needed here)
- Google Fonts loaded with `rel="preconnect"` and `display=swap`
- No unused CSS
- All CSS inlined into `<style>` tags in `<head>` OR in a single `styles.css` loaded with `<link>`
- No external JS libraries
- Images: use SVG for any icons/graphics; avoid raster images unless necessary
- Add `<meta charset="UTF-8">` 

---

## SEO Requirements (Target 100 Lighthouse SEO)

- Descriptive `<title>`: `P5: Automating Digital Accessibility | Georgia Tech C4G`
- `<meta name="description">` with a meaningful summary
- All links have descriptive text (no "click here")
- Proper heading structure
- `robots` meta tag: `<meta name="robots" content="index, follow">`

---

## Footer

Include a footer with:
- Course: Georgia Tech CS 6150 — Computing for Good
- Partner: Vision Aid Digital Accessibility Testing Team
- Link: https://dat.visionaid.org/
- Year: 2026

---

## Final Checklist Before Finishing

Before outputting the final files, verify:
- [ ] `lang="en"` on `<html>`
- [ ] Single `<h1>` on page
- [ ] Skip-to-content link present
- [ ] All five team members listed
- [ ] All four required content sections present (description, team, goal, lighthouse scores)
- [ ] Partner link to dat.visionaid.org present
- [ ] Fully responsive layout (no horizontal overflow)
- [ ] No placeholder `#` href links (use anchor IDs)
- [ ] Google Fonts loaded with `preconnect`
- [ ] Lighthouse score placeholders clearly marked for the team to fill in
