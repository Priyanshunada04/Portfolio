# Priyanshu Nada · Portfolio

Portfolio site for **Priyanshu Nada**, product designer focused on human-centered AI.

Live: https://nadadesign.netlify.app/

## Case studies

In homepage order:

1. **[INARA](https://inarahq.com/)**: an AI operations assistant for independent, family-run motels, which I founded. It drafts every guest reply with its reason and lets owners decide what runs on its own. Case-study images use the owner app's demo data for a fictional motel; Team schedule and Repairs are design boards for features in build.
2. **[Gonna](https://gonnaai.vercel.app/)**: save the plan, not just the reel. A working mobile web app built in Next.js with the Claude API; case-study images use a made-up student's week.
3. **Stern**: housing and roommates for students and interns, compared on budget, location, lease length and lifestyle together. HCI class project, team of 4; the working React app is built from [stern-app](https://github.com/Priyanshunada04/stern-app) and served at `/work/stern/app/`. Mock data is set at NYU Stern.
4. **StudyGator**: peer tutoring for SFSU courses. Software Engineering class project, team of 7, where I was front-end lead. Screenshots of the class server are saved in `assets/` in case it goes offline.
5. **Groundwork**: a context assistant for radiologists. Concept with a desktop prototype and Figma file.
6. **[Flow](https://flowbanking.netlify.app/)**: money tools for Gen Z inside group chats. Concept with a 21-screen prototype hosted at `/work/flow/prototype/`.
7. **Closet**: an AI wardrobe for busy students. Concept with a clickable prototype and Figma file.

More concepts (unnumbered): **Capstack**, funding data founders can trust, with a 6-screen prototype at `/work/capstack/prototype/`.

## Files

```
├── index.html                    ← homepage, no build step
├── 404.html                      ← custom not-found page
├── work/<project>/index.html     ← one case study per project
├── work/stern/app/               ← static build of stern-app
├── work/flow/prototype/          ← Flow prototype screens (hosted here)
├── work/capstack/prototype/      ← Capstack prototype screens (hosted here)
├── assets/
│   ├── site.css, site.js         ← shared by every page
│   ├── fonts/*.woff2             ← self-hosted Playfair Display, Outfit, IBM Plex Mono, subset to the site's characters
│   ├── preview/<project>-a       ← card images (and -b for INARA and Gonna's Before/After)
│   ├── og/<project>.jpg          ← 1200×630 share images
│   └── <project>-<name>          ← case-study images
├── Priyanshu_Nada_Product_Design_Resume.pdf
├── sitemap.xml, robots.txt
└── README.md
```

Images: every card and case-study image is served as AVIF and WebP at 1x/2x (`<name>-<width>.avif|webp`, used through `srcset`), with a JPEG fallback (`<name>.jpg`). No image carries EXIF, XMP or IPTC metadata. All app screens use demo data with fictional people.

## Accessibility

- Text meets WCAG AA contrast; nothing smaller than 12px
- Skip link, visible focus states, keyboard-operable menu (Esc closes it)
- Respects reduced-motion settings; content stays visible if JavaScript fails
- Descriptive alt text on every screenshot

## Contact

pnada.jobs@gmail.com · [LinkedIn](https://www.linkedin.com/in/priyanshunada) · [GitHub](https://github.com/Priyanshunada04)

## Site structure

- `index.html` is the homepage: hero with a proof strip, four lead project cards (01–04), compact rows for 05–07, a "More concepts" row, about, approach and contact.
- `work/<project>/index.html` holds one case study per page, served at `/work/<project>/`. Each opens with the same header: status badge, Tested line, Role · Team · Timeline · Tools · Links, and Key decision and Result callouts. "Next project" runs INARA → Gonna → Stern → StudyGator → Groundwork → Flow → Closet → INARA; Capstack's goes to INARA.
- `work/stern/app/` is the static build of stern-app (hash routing, relative paths). To update it: `npm ci && npx vite build` in stern-app, then copy `dist/` here.
- `assets/site.css` and `assets/site.js` are shared by every page.
- `assets/preview/<project>-a` (and `-b` for INARA and Gonna) are the card images. INARA and Gonna cards have a Before/After toggle button (`aria-pressed`); nothing changes on its own.
- Page-to-page transitions use cross-document View Transitions. Browsers without support simply load the page.
- No keyboard shortcuts beyond standard browser keys (WCAG 2.1.4).
