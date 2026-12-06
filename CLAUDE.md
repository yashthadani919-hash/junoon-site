# junoon co. website

Website for a friend's brand, junoon co. (India's first infrared Pilates studio, coming soon, plus "affordable premium" Pilates mats).

- **Main file:** `index.html` is the whole site. It's one file with no build step, using GSAP + ScrollTrigger + Lenis from CDNs. Images are Unsplash placeholders, set through `data-u` photo IDs.
- **Logos:** `brand/` holds the logo masks. Colour them with CSS `mask` + `background:currentColor`.
- **Live:** https://yashthadani919-hash.github.io/junoon-site/ (GitHub Pages from `main`). Commit + push = live in about a minute.
- **Preview:** `python3 -m http.server 8765`, then open http://localhost:8765
- **Backups:** `v*-backup.html` are old versions. They're git-ignored, so don't commit them.

## Rules from Yash
- **Look:** light, warm, premium. Never dark or horror-red.
- **Colours:** cream #E8DFD0, espresso #2B1A12, camel #C9A37F, terracotta #B4532F highlight.
- **Animation:** keep it animated but smooth. No heavy blend modes or filters on scroll.
- **Opening order:** the door opens, then the mat rolls out like a red carpet straight after.
- **Behind the door:** the "coming soon" sign, not people.
- **Check before reporting:** look at every change in Chrome first.

## Before a real launch
- **Waitlist:** it doesn't save emails on GitHub Pages yet. Add Formspree or move to Netlify.
- **Placeholders to replace:** prices, product photos, the story, the city/date, social links.
- **Checkout:** not built yet.
