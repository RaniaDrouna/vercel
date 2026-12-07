# Al Aridj Group Website

Multilingual corporate logistics website for Al Aridj Group, built with React, Vite, Tailwind CSS, and Framer Motion.

Supported languages: **English, French, and Spanish**.

## Content and asset handoff guide

The items below are the remaining metadata and media that should be provided before launch. Each item includes where it belongs in the project and how it will appear in the interface.

| Required item | What to provide | File / code location | Where it appears |
| --- | --- | --- | --- |
| Official logo package | Full horizontal logo, compact mark, light version, dark version, and favicon. Prefer transparent PNG or SVG. | Upload originals to `/home/ubuntu/webdev-static-assets/`; reference the uploaded `/manus-storage/...` path in `client/src/pages/Home.tsx`. Favicon goes in `client/public/`. | Header, footer, mobile navigation, browser tab, and social sharing metadata. |
| Hero photography | High-resolution, rights-cleared photo of containers, warehouse operations, port logistics, or bonded storage. Landscape orientation preferred: 16:9 or wider. | Upload to `/home/ubuntu/webdev-static-assets/`, then use the returned managed storage path in `Home.tsx` or CSS. | Full-bleed hero background behind the headline and network overview card. |
| Facility photography | One or more photos per facility, with the facility name, location, date, and usage rights. Recommended: 1600px wide or larger. | Originals outside the project in `/home/ubuntu/webdev-static-assets/`; managed paths stored in the facility data in `client/src/pages/Home.tsx`. | Facility/capability section, facility cards, and optional facility detail modal. |
| Client logos | Official SVG or transparent PNG logo for each reference client. Include the exact company name, preferred display name, country, and permission to display. | Upload originals outside the project; managed paths replace the current text placeholders in the client data in `Home.tsx`. | Animated client-reference grid and the project-detail modal. |
| Reference project details | For each client: project title, service provided, sector, country, route, cargo type, result/KPI, and publication approval. | `clientMeta` in `client/src/pages/Home.tsx`; longer case studies can move into a dedicated `clientCaseStudies.ts` data file. | Clickable reference-card modal, filtered by sector and country. |
| Social accounts | Official URLs for LinkedIn, Instagram, Facebook, X, YouTube, or other active accounts. | Replace the temporary `#contact` destinations in the `social-links` markup in `Home.tsx`. | Animated social-link row in the footer and mobile navigation/contact areas. |
| Facility metadata | Final facility name, address, GPS coordinates, opening hours, storage type, yard area, covered area, customs status, and contact number. | `storageSites` in `client/src/pages/Home.tsx`; final coordinates can also be used for the map embed. | Facilities section, location cards, map, and future facility detail views. |
| Team details | Approved names, job titles, phone numbers, email addresses, portraits, and consent to publish. | `people` in `Home.tsx`; portraits are uploaded to managed storage and added to each person record. | “People behind the movement” section and contact pathways. |
| Contact metadata | Final commercial phone, general email, operations email, WhatsApp number, postal address, and office hours. | Contact markup and localized `copy` object in `Home.tsx`. | Top bar, hero contact actions, contact section, footer, and mobile menu. |
| Legal/company metadata | Exact registered company name, capital, RC, NIF, NIS, VAT details if applicable, legal address, and approved public disclaimer. | Localized `copy` object and footer legal block in `Home.tsx`. | Footer legal column, legal note, and final SEO/compliance review. |
| Map data | Confirmed public address and coordinates for the office/facility map. | Map iframe URL in `Home.tsx`; replace the current approximate query after confirmation. | Contact section map. |
| SEO and sharing metadata | Final page title, meta description, canonical URL, Open Graph image, Twitter/X image, and favicon. | `client/index.html`; small icons and static metadata files go in `client/public/`. | Browser tab, search previews, social previews, and bookmarks. |
| Brand system | Approved red/black/neutral color values, typefaces, spacing preferences, and any brand usage rules. | CSS variables and typography in `client/src/index.css`; font links in `client/index.html`. | Entire visual system: buttons, cards, filters, modals, navigation, and states. |

## Current managed assets

The site currently references these WebDev-managed assets:

- `/manus-storage/al-aridj-logo_9775b010.png` — supplied Al-Aridj horizontal logo lockup.
- `/manus-storage/al-aridj-hero_72af8465.jpg` — cinematic logistics hero background.

These are already used by the header/footer logo and the hero background. If either asset is replaced, update the managed storage path rather than copying large files into `client/public/`.

## File structure

```text
al-aridj-group-site/
├── README.md                         # This handoff and content guide
├── client/
│   ├── index.html                    # Page title, fonts, SEO/social metadata
│   ├── public/                       # Small static files only: favicon, robots.txt, manifest
│   └── src/
│       ├── App.tsx                   # App shell and route entry
│       ├── index.css                 # Brand tokens, responsive layout, animations
│       ├── pages/
│       │   └── Home.tsx              # Localized content, reference data, UI sections
│       ├── components/               # Reusable UI primitives
│       ├── contexts/                 # Theme and app contexts
│       └── lib/                      # Shared utilities
├── server/                           # Template server; do not edit for content handoff
├── shared/                           # Shared template types/constants
└── webdev-static-assets/              # Local originals; outside the project when available
```

### Where content should be edited

- **Copy and translations:** update the `copy` object in `client/src/pages/Home.tsx` for English, French, and Spanish strings.
- **Services:** update the `services` array in `Home.tsx`. Each service has localized `title` and `text` values plus a Lucide icon.
- **Facilities:** update `storageSites` with localized names, descriptions, capacity data, and final coordinates.
- **References:** update `clients` for visible names/subtitles and `clientMeta` for sector, country, and modal project details.
- **People:** update the `people` array with approved contact details and managed portrait paths.
- **Visual styling:** update tokens and component styles in `client/src/index.css`; avoid putting one-off colors directly into JSX.
- **SEO and fonts:** update `client/index.html`.

## Asset upload workflow

Large images and media must not be stored in `client/public/` or `client/src/assets/`.

1. Keep the original file in `/home/ubuntu/webdev-static-assets/`.
2. Upload it with:

   ```bash
   manus-upload-file --webdev /home/ubuntu/webdev-static-assets/asset-name.png
   ```

3. Use the returned `/manus-storage/...` path in the React or CSS implementation.
4. Keep a descriptive filename and preserve the original outside the project for future replacement.
5. Confirm that the asset is rights-cleared and supplied at sufficient resolution before launch.

## Current interaction behavior

- Reference cards can be filtered by **sector** and **country**.
- Filter changes use animated layout transitions.
- Clicking or keyboard-activating a reference opens a project-detail modal.
- The modal supports **Enter**, **Space**, **Escape**, close-button, and outside-click behavior.
- Client cards and social links use scroll-reveal animations.
- The mobile navigation uses the staggered animated menu.
- The page supports English, French, and Spanish content switching.
- Reduced-motion users receive non-animated fallback states.

## Final launch checklist

- [ ] Replace all placeholder social URLs.
- [ ] Replace client text placeholders with approved logos.
- [ ] Replace generic reference descriptions with approved project details.
- [ ] Provide final facility photography and coordinates.
- [ ] Confirm all contact, legal, and company metadata.
- [ ] Add favicon and final Open Graph image.
- [ ] Confirm image rights and accessibility alt text.
- [ ] Test all three languages on desktop and mobile.
- [ ] Run `pnpm check && pnpm build` before publishing.
