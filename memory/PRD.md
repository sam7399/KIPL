# KIPL Corporate Website — Product Requirements

## Original Problem Statement
Build a production-grade corporate marketing website for Krystal Ingredients Pvt. Ltd. (KIPL), a specialty chemicals / aroma chemicals manufacturer that is a wholly-owned subsidiary of Gem Aromatics Ltd. The site targets global B2B customers with a premium, corporate, trust-forward aesthetic. 10 landing-page sections + subpages for Products, Manufacturing, Sustainability, Contact. Palette: Deep Navy (#0A192F) + Emerald (#10B981). Animations: looping molecular bonds (SVG/CSS), reveal-on-scroll, hover scale 1.02.

## User Personas
- **Global procurement / B2B buyer** — evaluating vendor trust, compliance, scale.
- **Fragrance / flavor / pharma formulator** — looking at product specs and custom-synthesis capability.
- **ESG / sustainability analyst** — reviewing compliance & environmental posture.
- **Export & distribution partners** — initiating commercial conversations.

## Core Requirements (static)
- 10-section landing page (Hero → Contact).
- Subpages: /products, /manufacturing, /sustainability, /contact.
- Sticky glassmorphism navbar + mega footer with Mumbai HQ + Dahej addresses.
- CSS/SVG molecular hero animation (no WebGL).
- Industries rendered as a Bento-box grid with macro photography.
- Dahej facility interactive hotspot map (Reactions, Distillation, QC Lab).
- Deep-emerald Sustainability section with pillars + ESG report CTA.
- Marquee compliance badges (ISO 9001/14001/45001, REACH, FSSC 22000, GMP, Kosher, Halal, FDA DMF, EcoVadis).
- Contact "Request Consultation" form persisting to MongoDB.

## Stack
- **Frontend**: React 19 (CRA) + Tailwind + framer-motion + shadcn/ui + sonner toasts.
- **Backend**: FastAPI + Motor (MongoDB async).
- **Fonts**: Outfit (display), Manrope (body), JetBrains Mono (accents).

## What's Been Implemented (2026-02)
- Full landing page with all 10 sections (Hero, About+Timeline, Products rail, Industries Bento, Dahej hotspots, Sustainability, R&D lab, Compliance marquee, Contact).
- 4 subpages: Products, Manufacturing, Sustainability, Contact.
- Sticky glass navbar with mobile hamburger panel + mega footer.
- Backend endpoints: `GET /api/`, `POST /api/inquiries`, `GET /api/inquiries`, legacy `/api/status`.
- Pydantic validation on inquiries (EmailStr, allowed inquiry_type set, length limits).
- Framer-motion reveal-on-scroll, stagger, 20px slide-up as per design guidelines.
- CSS/SVG molecular hero scene with pulsing nodes, dashed bonds, slow rotation, floating molecules.
- Contact form E2E: UI → POST /api/inquiries → MongoDB persistence verified.
- Testing-subagent iteration 1: backend 100%, frontend 100% pass.

## Prioritized Backlog
### P1
- Admin dashboard to view/export inquiries (CSV).
- Rate-limiting + reCAPTCHA on `POST /api/inquiries`.
- Real PDF for Sustainability report download (currently placeholder).
- Individual product-family detail routes (`/products/aroma-chemicals`, etc.).

### P2
- Blog / Press releases module.
- Multilingual (EN / JA / DE / FR) toggle for export markets.
- Interactive Dahej facility 3D walkthrough (Three.js).
- Newsletter signup on footer.

## Next Tasks
- Gather client-approved product SKU list & technical data sheets.
- Add SEO metadata + OpenGraph images per route.
- Connect `info@krystalingredients.com` inbox + add auto-responder on inquiry.
