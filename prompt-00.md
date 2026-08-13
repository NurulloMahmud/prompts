# Prompt 00 — Build the landing page

> Start here, in an empty folder. Everything after this edits what this creates.

---

Build me a static landing page for a software agency. Plain HTML, CSS and
JavaScript — no framework, no build step, no backend. Structure it as
`index.html`, `css/main.css`, `js/main.js`, and an `img/` folder.

**About the agency — Nahl Group**

Nahl Group is a software agency that helps businesses operate more efficiently
through technology and automation. We take manual, repetitive, or fragmented
business processes and replace them with custom software, integrations, and
automated workflows that save time and reduce error.

Our work spans backend systems, API integrations, internal tools, data pipelines,
AI/LLM-powered features, and automation across whatever stack a client needs.

We specialize in the **trucking and logistics industry in the USA** — that's where
most of our domain knowledge and client relationships live. Treat trucking as the
primary vertical, not the only one.

"Nahl" means **bee** in Arabic. Brand colours: yellow `#FED406`, black `#050505`,
white `#FCFCFC`. Create a simple flat SVG logo in `img/logo.svg` — yellow
hexagons arranged like a honeycomb, connected by thin lines — and use the
wordmark "Nahl Group" beside it.

**Sections, in this order**

1. **Nav** — logo left; anchor links to What we build / Trucking / Founders /
   Projects / Contact.
2. **Hero** — dark. Eyebrow pill "Software agency for trucking & logistics",
   headline "We automate the busywork that slows your business down", a short
   subheading, two buttons ("Start a conversation" → `#contact`, "See our work" →
   `https://projects.nahl.uz`), and three small trust badges.
3. **Who we are** — heading "A software agency built around your operations" and
   a paragraph explaining that we study how a business actually runs and replace
   the slow, error-prone parts with software that fits.
4. **What we build** — a grid of six service cards (workflow automation, API
   integrations, custom internal tools, AI & LLM features, data pipelines,
   trucking operations), each with a title and a short description.
5. **Our niche** — "Specialists in trucking & logistics", a paragraph, and a
   checklist of four items: dispatch & load management automation; driver
   settlements & payroll workflows; ELD, TMS & load-board integrations;
   compliance & document processing.
6. **Founders** — two cards. Nurulloh Mahmud (co-founder, systems builder) and
   Rahmatolloh Oktyabirov (co-founder, finance & operations automation). Each has
   a photo, role, short bio, and a link to an Instagram profile. Use placeholder
   images in `img/founders/` that I can swap later.
7. **Projects CTA** — a band linking out to `https://projects.nahl.uz`.
8. **Contact** — `contact@nahl.uz`, our Instagram
   `https://www.instagram.com/nahl_group/`, and a contact form with name, email,
   company, phone and message fields. Include a hidden honeypot field for spam.
   Point the form's `action` at a placeholder I can later swap for a form
   service, and leave a comment saying so.
9. **Footer** — links and contact details.

**Requirements**

- **SEO**: it should rank for "software agency", "agency for trucking companies",
  and "software agency for trucking companies". Include a strong `<title>`, meta
  description, keywords, Open Graph and Twitter tags, JSON-LD structured data for
  a ProfessionalService, plus `robots.txt` and `sitemap.xml`.
- **Fully responsive** — mobile, tablet, desktop.
- Professional and confident, using the brand colours above.
- Keep the code readable and well organised — it's going to be edited a lot.

---

**Result:** a complete static landing page you can open directly in a browser.
