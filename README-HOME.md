# Momma Village – Home Page Implementation

This folder contains a ready-to-drop-in recreation of the Wix home page layout, built for your existing Astro + Cloudflare project.

## Files Created

```
src/
├── assets/
│   └── hero-family.jpg          ← the family photo you provided
├── components/
│   ├── Header.astro             ← nav, search, cart
│   ├── Hero.astro               ← full-width family photo + title
│   ├── VillageCard.astro        ← reusable card for the 6 villages
│   ├── CircleButton.astro       ← yellow circular CTAs
│   ├── FloatingElements.astro   ← right-side socials + Let's Chat!
│   └── Footer.astro             ← light-blue footer
├── layouts/
│   └── Layout.astro             ← base HTML + fonts
├── pages/
│   └── index.astro              ← the home page (assembles everything)
└── styles/
    └── global.css               ← colors, typography, reset
```

## How to Use in Your Real Repo

1. Copy the contents of this `momma-village` folder into your local clone of  
   `https://github.com/xDovahkiin/momma-village`

2. Make sure you have the image asset:
   ```
   src/assets/hero-family.jpg
   ```

3. Install / run as usual:
   ```bash
   npm install
   npm run dev
   ```

4. When you’re happy, deploy:
   ```bash
   npm run deploy
   ```

## Placeholder Links (easy to find)

Every link that is still a placeholder is marked with a comment like:

```astro
href="/about"   // ← placeholder
```

**Header nav** (`Header.astro`):
- HOME → `/`
- ABOUT → `/about`
- CONTACT → `/contact`
- Portfolio → `/portfolio`
- Shop → `/shop`
- More... → `#more`
- Cart → `/cart`

**Home page** (`index.astro`):
- JOIN OUR VILLAGES circle → `/join`
- Each of the 6 village cards → `/villages/teen`, `/villages/pregnancy`, etc.
- ABOUT MOMMA VILLAGE circle → `/about`
- OUR RESOURCES circle → `/resources`

**Floating elements** (`FloatingElements.astro`):
- Instagram / Facebook / TikTok → external placeholders
- Let's Chat! button → `#chat`

## Design Notes

- Fonts: **Inter** (body) + **Playfair Display** (big elegant titles)
- Accent color: soft yellow `#f5d76e` (matches the Wix circles)
- Footer background: soft blue `#cce8f5`
- Hero image uses Astro’s built-in `<Image>` component for automatic optimization
- Village card images are currently Unsplash placeholders – swap the URLs in the `villages` array when you have final photos
- Floating social icons + “Let’s Chat!” button match the Wix layout

## Next Steps You Might Want

- Replace the 6 Unsplash images with real photos
- Create the individual village pages
- Wire up the chat button / search if desired
- Add a mobile menu implementation for the hamburger icon
- Adjust spacing / typography after your wife reviews
