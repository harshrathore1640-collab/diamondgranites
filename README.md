# Diamond Granites And Marble — Website

Single-page business website for **Diamond Granites And Marble** (@diamondgranites), Bengaluru, Karnataka — built from the business's Instagram profile and its public listings.

**Live page:** `index.html` — one self-contained file (HTML + CSS + JS, no build step, no dependencies). Open it directly in a browser or host it on any static host (GitHub Pages, Netlify, Cloudflare Pages).

---

## Profile details used

Everything below was taken from the Instagram profile and public business listings. Values that could not be verified are marked as placeholders.

| Field | Value | Source |
|---|---|---|
| Business name | Diamond Granites And Marble | Instagram @diamondgranites |
| Tagline / bio | "TRUST IS WHAT WE BUILD" | Instagram bio |
| Description | Dealers in all types of Granites & Marbles | Instagram bio |
| Group | MDR Solanki Group of Companies (@pavan_solanki151) | Instagram bio |
| Instagram | https://www.instagram.com/diamondgranites/ | Instagram |
| Facebook | https://www.facebook.com/diamondgranitesandmarbles/ | Facebook page |
| Maps pin | Google Maps place (linked from Instagram bio) | Instagram bio |
| Address | Sy. No. 74, Mantapa Village, Ragihalli Gate, Jigani Main Road, Bengaluru, Karnataka 560105 | TradeIndia company profile |
| Business type | Supplier / trading company — granite, all kinds of marble, imported and Indian marble | TradeIndia company profile |
| Phone / WhatsApp | +91 72040 10151 | given by the business owner |

### Followers seen while building this

The public profile page showed two different follower counts on different days (1,917 and 2,193). The site does not display follower numbers — those change constantly and are better read live on Instagram.

### What could not be extracted

- **Post captions and gallery photos.** Instagram served the profile header (name, bio, link) but blocked the post grid and captions behind a sign-in prompt, so no post images or captions were used. The product images on the site are clearly-labelled reference stone photos from Wikimedia Commons, not the business's own photos.
- **Phone number, email, opening hours, founding year.** None of these are public in the Instagram bio. The phone number is a placeholder.

---

## What the site does

- Sticky header with mobile menu, hero with the "Trust is what we build" positioning.
- **Collections**: Granites, Marble, Imported Stone.
- **Product catalogue** (11 stone families: black/pink/grey granite, granite slabs & blocks, white, beige/cream and green marble, marble slabs & blocks, imported granite, imported marble, staircase & counter tops) with category filters, search, a detail modal, and a persistent enquiry list saved in `localStorage`.
- **Enquiry list drawer**: name, phone, delivery city and requirements, which opens a pre-filled WhatsApp message.
- **Contact section**: phone, yard address, Google Maps link, Instagram and Facebook, plus an enquiry form that also composes a WhatsApp message.
- SEO: title, description, Open Graph tags and `HomeAndConstructionBusiness` JSON-LD structured data.

## Instagram media (Our Work gallery)

The **Our Work** section shows 39 posts from [@diamondgranites](https://www.instagram.com/diamondgranites/) — 25 reels, 12 photos and 2 carousels — each linking to its original post. All images are in `media/`, named by the post's shortcode (e.g. `media/DgrSxy7mARB.jpg`). The caption shown on hover is the opening of the post's real caption.

**How the images were obtained:** the browser session signed in to Instagram downloaded each post's own image at 1080px through Instagram's `/p/<shortcode>/media/?size=l` route. Instagram's direct CDN URLs are signed and expire, so they are not used in the site.

**Videos:** the reels' `.mp4` files are not exposed by Instagram's pages any more, so the gallery shows each reel's own poster frame (its cover image) with a Reel badge, and clicking it opens the reel on Instagram. To embed playable video instead, download the reels and put the files in `media/` — the gallery tiles can then use a `<video>` element.

**Not covered:** the account has 46 posts; 39 were reachable through the grid (Instagram stopped loading further back). The remaining ~7 older posts can be added the same way from their links.

## Things to update before publishing

1. **Phone number** — replace the placeholder `919999999999` (and the displayed `+91 99999 99999`) in `index.html` with the real business number. It appears in `const PHONE` in the script and in the `tel:` / `wa.me` links.
2. **Photos** — the Our Work gallery already uses the business's own Instagram photos; the product catalogue still uses Wikimedia Commons reference images. Swap those for own slab photos when available, and keep the disclosure line at the bottom accurate.
3. **Business facts** — founding year, opening hours, GST/legal entity name and email, if you want them shown.
4. **Product list** — the 11 categories are generic stone families, not a verified inventory; adjust to what the yard actually stocks.

## Run locally

```bash
# any static server works
python -m http.server 8000
# then open http://localhost:8000
```
