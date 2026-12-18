# WAKANDA STITCHES

**Modern African Luxury × Contemporary Couture**

An editorial multi-page portfolio concept for a fictional Nigerian fashion house. The creative direction places Nigerian craftsmanship and traditional dress at the centre, presented through a restrained contemporary editorial system.

## Stack
- Astro 5 — routing and server-rendered pages
- Svelte 5 — responsive interactive navigation
- TypeScript
- Tailwind CSS 4 via the official Vite plugin
- GSAP — reserved for purposeful motion sequences as the experience evolves
- Vercel — deployment target

## Run locally
```bash
npm install
npm run dev
```

## Routes
- `/` — homepage
- `/collections` — collection overview
- `/collections/menswear`
- `/collections/womenswear`
- `/collections/occasionwear`
- `/bespoke` — tailoring process
- `/about` — the house
- `/contact` — enquiry concept

## Design system
- Midnight navy: `#171B3C`
- Forest green: `#354B3D`
- Soft ivory: `#F1EEE6`
- Remixa is the intended display family. The supplied archive's accompanying licence states personal use only; production web use requires the appropriate web licence.
- Editorial imagery currently references Unsplash-hosted images and should be reviewed for final asset selection and licensing before commercial use.

## Quality checks
GitHub Actions runs `npm run check` and `npm run build` on pushes and pull requests targeting `main`.

## Notes
The contact form is a front-end concept and opens the visitor's email application. It does not store or submit enquiries to a backend.
