# Portfolio

Personal site and portfolio — **[gsuxd.dev](https://gsuxd.dev)**

A single-page React app (Vite) listing selected projects, the stack behind each one, skills and certifications. No CMS, no build-time content API: the content lives in `src/portfolio.js`, so adding a project is a one-object change.

---

## What's on the site

| Project | Stack | Live |
|---|---|---|
| **Stax Store** — multi-category e-commerce storefront and admin panel | Next.js, Supabase, Tailwind CSS, Docker Compose, Nginx | [demo](https://stax-store-mu.vercel.app/demo) |
| **Grupo Empresarial One** — multi-level referral platform with sales tracking and commissions via webhooks | Next.js, Tailwind CSS, Prisma, PostgreSQL | [live](https://redes.grupoempresarialone.com/) |
| **TECHSO** — landing page for an oil-industry services contractor | Static HTML, Tailwind CSS | [live](https://techso.lat/) |
| **Joie Driver** — ride-hailing driver app | Flutter, Firebase Functions, Firestore, Messaging | [Play Store](https://play.google.com/store/apps/details?id=com.keego.keegochat) |
| **H2O Gestión** — water-meter telemetry system with an on-device computer-vision module | Express.js, PostgreSQL, Flutter, Computer Vision | — |
| **Keebot** — messaging app for 10,000 users with identity verification and recurring payments | Express.js, Flutter, REST APIs | [Play Store](https://play.google.com/store/apps/details?id=com.keego.keegochat) |
| **Aventuras Bonitas** — P2P transactional platform with automated bank reconciliation and payment gateways | Django, Redis, Docker Compose, Nginx | — |
| **Tráemelo PF** — multi-vertical delivery platform with three Flutter apps and an MQTT ingestion pipeline | Laravel, Flutter, Redis, MQTT, AWS, Docker Compose | [live](https://traemelopf.com/) |

The site also carries a skills list and links to the HackerRank certifications.

---

## Running it locally

```bash
yarn install
yarn dev      # http://localhost:5173
```

```bash
yarn build    # -> build/
```

---

## Project layout

```
src/
├── portfolio.js          # all the content: projects, skills, certifications, contact
├── App.jsx
├── components/           # About, Projects, Contact, Navbar, Footer, …
├── contexts/theme.jsx    # light/dark toggle
└── index.jsx
```

**Content is data, not markup.** `src/portfolio.js` exports `header`, `about`, `projects`, `skills`, `certifications` and `contact`. The components render whatever is there, so the portfolio and the code stay separate concerns.

---

## Deployment

Built as a static site and served from GitHub Pages on the `gh-pages` branch. The custom domain is set with a `CNAME` file (`gsuxd.dev`).

The `homepage` in `package.json` and the `base` in `vite.config.js` must match the domain the site is served from — otherwise the asset paths break.

---

## Credits

Built on the [Cleanfolio](https://github.com/rajshekhar26/cleanfolio) template by Raj Shekhar, substantially reworked since.

---

## License

MIT
