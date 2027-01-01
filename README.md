# HRA Digital Services — Website Version 3

Status: **Approved by Raza and deployed to GitHub Pages.** Founder avatar is embedded in index.html for connector deployment; other assets are served from assets/.

## How to preview

- **Easiest:** open `HRA_Website_V3_Standalone_Preview.html` in any browser/phone.
  All images are embedded; it shows a "V3 PREVIEW — not deployed" ribbon.
- **Deploy-ready set:** run a local server in this folder and open the address:

  ```bash
  python3 -m http.server 8000
  # http://localhost:8000/
  ```

  (A server is needed for the service worker/PWA; `file://` is fine for visual review.)

## Files

| File | Purpose |
|---|---|
| `HRA_Website_V3_Standalone_Preview.html` | Single-file preview (embedded assets + preview ribbon) |
| `index.html` | Deploy-ready homepage (no ribbon) |
| `privacy.html` / `terms.html` | Privacy Policy / Terms of Service (all 21 prices in Terms) |
| `robots.txt` / `sitemap.xml` | Search-engine files (point to the live GitHub Pages URL) |
| `manifest.webmanifest` / `sw.js` / `assets/icon-*.png` | PWA support |
| `assets/` | Optimized WebP: logo, cover, video-ads poster, founder avatar (900px + 480px) |
| `CHANGE_REPORT.md` | What changed vs V2, validation results, approval checklist |

## What V3 adds

- Raza's approved premium cartoon avatar as the hero centrepiece (rotating
  rainbow "portal" ring, floating category chips, sparkles) and in Founder.
- Magical animated dark theme: aurora glows, twinkling starfield, animated
  gradient headline, services marquee, reveal-on-scroll, glass cards,
  shimmer buttons, floating WhatsApp button.
- Each of the 7 categories has its own theme colour, 3D-style icon, glow,
  sub-services and tools/platforms chips:
  Website = blue, E-commerce = green, Branding = pink,
  Video = purple/gold, Paid = orange, Digital = teal, Content = coral.
- 2027 Offers: accessible tabs (click + arrow/Home/End keys), all 21 approved
  packages, Growth = Recommended, Video tab open by default.
- Performance-safe: no frameworks, no web fonts, no iframes, no external
  requests. Animation uses transform/opacity only and is fully disabled under
  `prefers-reduced-motion`. Hero parallax only on fine-pointer devices.

## Contact / form behaviour (honest)

- WhatsApp: +92 312 2815095 (`https://wa.me/923122815095`) with
  service/package-specific prefilled messages (34 links).
- WhatsApp Channel: https://whatsapp.com/channel/0029VaOj1OyJZg4GDBMf9b3O
  (broadcast only, clearly separated from direct chat).
- Email: hassanworks26@gmail.com
- Social links: only live profiles — Facebook, Instagram, YouTube,
  Pinterest, GitHub. No LinkedIn/TikTok/X placeholders.
- Inquiry form validates input, then opens WhatsApp or the visitor's email
  app with the message prepared. **The visitor must press send there.**
  The site never claims the inquiry was stored/submitted (static hosting,
  no backend).

## Prices (approved 2027 Offers)

| Service | Starter | Growth | Pro |
|---|---:|---:|---:|
| Website Development | PKR 24,999 | PKR 44,999 | PKR 79,999 |
| E-commerce Development | PKR 39,999 | PKR 69,999 | PKR 119,999 |
| Graphic Design & Branding | PKR 9,999 | PKR 19,999 | PKR 34,999 |
| Video Advertising (fixed) | PKR 5,999 | PKR 9,999 | PKR 14,999 |
| Paid Advertising | PKR 19,999/mo | PKR 34,999/mo | PKR 54,999/mo |
| Digital Marketing | PKR 24,999/mo | PKR 44,999/mo | PKR 74,999/mo |
| Content Marketing | PKR 14,999/mo | PKR 27,999/mo | PKR 44,999/mo |

Non-video prices are launch "starting from" rates; final quotation after
requirements. Ad spend/domain/hosting/third-party costs separate.
No sales/lead/result guarantee. No invented clients, testimonials or stats;
demo portfolio items are labelled as demos. No female imagery.

## Deployment — only after Raza's approval

1. Raza reviews the standalone preview on his phone + a desktop.
2. Confirm avatar, colours, copy, prices and terms.
3. Back up the current live repository state.
4. Copy the **contents** of this folder (except the standalone preview and
   reports) to the GitHub Pages repo root, preserving `assets/`.
5. Commit/push only on explicit approval; then verify live homepage,
   privacy, terms, robots, sitemap, manifest, WhatsApp links and form.
6. Custom domain / GA4 / Meta Pixel: not included; add only with approved
   price/IDs, then update canonical/OG/schema/robots/sitemap URLs.
