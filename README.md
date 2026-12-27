# Viewpoint Method website

Live at https://www.viewpointmethod.com (GitHub Pages, custom domain via the CNAME file). DNS is on Namecheap BasicDNS: four A records for the bare domain to GitHub Pages, `www` CNAME to holaigaijql.github.io, and Namecheap email forwarding.

Static pages: `/`, `/method/`, `/plan/`, `/the-guru-theory/`. All images and videos are in `assets/` and `assets/media/`; nothing loads from Wix. YouTube thumbnails on the homepage load from YouTube.

Media sources in `assets/media/`:
- Viewpoint Method's own photos and the story video (copied from the former Wix site).
- `in-person.jpg`, `one-on-one.jpg`, `text-based.jpg`: Unsplash (Unsplash License).
- `hero.mp4`, `hero-small.mp4`, `hero.jpg`: Pexels video 5354680 by Magda Ehlers (Pexels License), cut from a locked-off stretch (2.9s to 16.2s) into a seamless 10.2s crossfade loop. The same loop is used as the podcast background.
- `plan-hero.jpg`: Pexels photo 35097802 by David Kanigan (Pexels License).
- `dock.jpg`: Pexels photo 16157573 by Merve (Pexels License).

Redirect pages keep old links working: `/book` (business card QR, to thegurutheory.guru), `/connect`, `/joinus`, `/blank`, `/blank-1`, `/coaching`, `/message`. Unknown paths go to the homepage via `404.html`.
