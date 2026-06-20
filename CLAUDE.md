# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repo contains the static multi-page website for **ROPAGRI SRL**, a family-run agricultural company based in Berloz, Belgium (since 1993). There is no build system, no package manager, and no test suite — each `.html` file is a fully self-contained, standalone page (inline `<style>` and `<script>`, no external JS/CSS files besides Google Fonts and embedded YouTube/OpenStreetMap iframes).

The site targets professional clients only (exploitants agricoles, professionnels du secteur, partenaires agricoles) — tone is sober, factual and experience-led. Avoid sales-y language ("leader", "meilleurs", "exceptionnel", "devis gratuit"), precise tonnage/volume figures, and over-emphasis on the phone number; prefer the contact form/email.

Content is in French (no accents used in copy/strings — e.g. "recolte" not "récolte", "a Berloz" not "à Berloz" — keep this convention consistent).

## Running / previewing

There's nothing to build. Open an HTML file directly in a browser, or serve the directory with any static file server, e.g.:

```bash
python3 -m http.server 8080
```

Then navigate between pages via the top nav (asset paths are relative, e.g. `assets/banner/4.webp`).

## Repository structure

The site is a 6-page static site, each page a standalone top-level `.html` file:

- `index.html` — Accueil: hero, presentation, the 4 service cards, photo carousel, video flow, contact CTA.
- `pomme-de-terre.html` — Pomme de terre de A a Z: 7-step process (preparation des terres -> plantation -> protection/suivi -> arrachage -> transport -> stockage -> mise en caisse) + filtered video flow (Plantation/Arrachage-Recolte) + contact CTA.
- `gestion-exploitation.html` — Gestion complete d'exploitation: 5-step service breakdown, "20+ ans" highlight, plus a `#travaux` section (Travaux agricoles et prestations exterieures) with a filtered video flow (Semis/Moisson) + contact CTA.
- `materiel.html` — Parc materiel: fleet grid (tracteurs, camions, arracheuses, moissonneuse-batteuse, machines specifiques), photo carousel, full video flow, contact CTA.
- `a-propos.html` — A propos: histoire, "Evolution de l'entreprise" section (placeholder for old photos), values list, discreet recruitment/team block, contact CTA.
- `contact.html` — Contact: filtering form (mailto-based, no backend) + coordinates box + OpenStreetMap embed.
- `assets/banner/` — header/hero and carousel images (`.webp`): `4.webp`, `6.webp`, `7.webp`, `9.webp`
- `assets/realisations/` — project/work photo gallery images (`.webp`): `1.webp`, `2.webp`, `3.webp`, `5.webp`, `8.webp`, `10.webp`, `11.webp`
- `assets/logo/` — logo assets (currently empty besides `.gitkeep`; site currently uses a text wordmark "ROP/AGRI")

Only these 11 images exist in total — they are deliberately reused across multiple sections/pages (carousels, feature bands, fleet/evolution cards). Don't reference image paths that don't exist; check the directory first.

Each HTML comment block near the end of `<body>` lists a "Checklist medias" — media (photos/videos) the client still needs to provide for that page. Update/remove these as real media is integrated.

## Page architecture (per page)

Every page shares the same structure and design tokens (duplicated per file, not shared):

1. **CSS variables** (`:root`) define the shared palette — sober "agricole haut de gamme" theme: `--bg`/`--bg-2`/`--panel` (blanc casse/beige), `--green`/`--green-2` (vert fonce, brand color), `--leaf` (accent vert clair on dark backgrounds), `--accent` (beige/gold, used sparingly for underlines/CTAs), `--ink`/`--muted` (text). When adjusting the look, change these tokens consistently across all 6 files rather than hardcoding colors.
2. **Top nav** (`.topbar`/`.nav`) is identical across pages — six links to the page files (`index.html`, `pomme-de-terre.html`, `gestion-exploitation.html`, `materiel.html`, `a-propos.html`, `contact.html`) with `class="active"` on the current page's link.
3. **Page header** — `index.html` has a full-height `.hero` with an autoplaying muted YouTube background; the 5 other pages use a shorter `.page-header` with a background image from `assets/` plus a dark green overlay gradient.
4. **Photo carousel** — driven by `initCarousel(trackId, stateId, prevId, nextId, items)`. `items` is an inline array of `{src, alt, caption}` pointing at files in `assets/banner/` and `assets/realisations/`. The function builds `<figure class="carousel-slide corners">` elements into `.carousel-track` (inside `.carousel-viewport`), shows 3/2/1 slides responsively (1080px/720px breakpoints), slides via `transform: translateX()`, loops via `go(delta)`/`maxIndex()`, hover-zooms images, and auto-advances every 5s. Present on `index.html` and `materiel.html`, each using all 11 images with its own captions.
5. **Video flow** — driven by `initVideoFlow(playerId, categoryId, railId, statusId, prevId, nextId, videos)`. `videos` is an inline array of `{id, title}` (YouTube video IDs). Categories are auto-derived from keywords in `title` via `detectCategory()` (Plantation / Arrachage/Recolte / Semis/Moisson / Autres travaux). Auto-advances every 45s, muted autoplay. Each page passes its own curated subset of the 12 known video IDs.
6. **Feature parallax band** — a `.feature.reveal` block (oversized absolutely-positioned `img.feature-media` inside an `overflow:hidden` container, dark gradient `::before` overlay, `.feature-content` with `.kicker`/`h4`/`p`). Each of the 6 pages has at least one, used to showcase a photo alongside a short message. Parallax offset is computed by `initParallax()`, a shared scroll-listener that translateY's every `.feature-media` based on its container's position relative to the viewport center — call `initParallax()` once per page if `.feature` elements are present.
7. **Scroll reveal** — elements with class `.reveal` fade/slide in via `IntersectionObserver`; add `.reveal` to new sections/cards that should animate in. For grids of repeated items (e.g. `.repere`, `.service`, `.fleet-item`, `.step`, `.value`, `.evolution-card`), put `.reveal` on each individual item (not the wrapping grid) and add staggered `transition-delay` rules per `:nth-child` so items animate in sequence.
8. **Shared footer** — coordinates, TVA, social links and a full site nav, identical across pages.

## Conventions when editing or adding pages

- Keep everything in a single file per page (no shared CSS/JS files) — duplicate the `:root` tokens, nav, footer and any reused JS (`initCarousel`/`initVideoFlow`/`initParallax`) into each file you touch.
- Real contact info (email, phone, addresses, VAT `BE 0450.392.081`, social links) is hardcoded in the footer (and in `contact.html`'s coordinates box) — keep it consistent and accurate across all pages. Current phone: `+32 475 82 31 86` (kept discreet — not in the hero or as a primary CTA).
- The contact form on `contact.html` has no backend: on submit, JS builds a `mailto:info@ropagri.be` link with subject/body assembled from the field values. Keep this pattern if adding more form fields.
- The homepage hero background uses an autoplaying, muted, looping YouTube iframe; video IDs throughout reference real Ropagri YouTube content — don't invent placeholder IDs.
- Image references must point to existing files under `assets/banner/` or `assets/realisations/` (check the directory before adding new `src` paths). Update the relevant "Checklist medias" comment when new media is added or still needed.
