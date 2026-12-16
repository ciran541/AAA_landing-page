# Above All Aircon landing page

## Folders

- `site/` is the live page. Upload everything inside it and keep the folder structure the same.
  - `index.html` is the page itself (text, styling and behaviour)
  - `img/` holds photos, the logo mark and video covers
  - `video/` holds videos we host ourselves
  - `fonts/` holds the Figtree font
- `source/` is for originals. Do not upload it.
  - `original-page.html` is the page before the redesign
  - `photos/` holds the job photo collages from the website
  - `videos/` is for original video files, such as the three Facebook reels
  - `logo/` holds the full logo

## Common changes in `site/index.html`

- **Prices** appear in four kinds of places. Search for `2,388`, `2,888` and `3,688` and change every one:
  the page title and description, the main headline, the price table, and the `PRICE` line in the script near the bottom.
- **Phone number:** search for `89910018` and `8991 0018`.

## Tracking (Tag Manager and GA4)

Both IDs go in the `TRACKING` block near the top of `site/index.html`: `GTM_ID` and `GA4_ID`. An empty ID means that tag does not load.

The page reports these events to both:

| Event | When | Detail |
|---|---|---|
| `whatsapp_click` | any WhatsApp button | `placement`: hero, floor-plan, prices, form or bar |
| `call_click` | any phone link | `placement`: header, faq or footer |
| `video_play` | a video starts | `video`: which one |

- GA4 loads from the page. Do not also add a GA4 page view tag inside Tag Manager, or visits count twice. Use Tag Manager for Google Ads, Meta and the rest.
- In GA4, mark `whatsapp_click` and `call_click` as key events.
- In GA4, open the web data stream, choose "Redact data" and add `text` as a URL query parameter. This keeps WhatsApp message wording out of reports.

## Videos

- The installation film is `site/video/installation-day.mp4`. It plays from our own site.
- The three home videos play from Facebook, so those reels must stay public.
