# Plinary — Website Design Brief

> Read this file before any design or front-end work on this site.
> The current site works but looks generic. The goal of the redesign is a site
> that feels distinctive, calm and credible — not like a template.

---

## 1. What Plinary is

**Plinary — Disciplined Intelligence.**
An independent consultancy that helps companies work smarter and more organized,
using data, automation and structured project management.

- **Owner:** Alejandro Mejia Ballesteros (data analytics & automation consultant)
- **Based in:** Niagara Falls, Ontario, Canada. Serves clients remotely.
- **Not:** agriculture, a big agency, or an "AI hype" startup.

**One-line promise:** Less chaos. More focus.

---

## 2. Who the site is for

1. **Primary:** Operations, finance and customer-experience managers at small and
   mid-size companies who are drowning in spreadsheets and manual reports.
2. **Secondary:** Directors and executives looking for a reliable data/automation
   partner, plus recruiters and agencies checking credibility.

They're busy, a bit skeptical of AI buzzwords, and want proof that Plinary can
deliver.

---

## 3. What a visitor should do (in this order)

1. **Understand in 5 seconds** what Plinary does and who it's for.
2. **See proof:** services, real examples, how the work gets done.
3. **Get in touch:** book a call or send an email.

Every page should end with a clear path to contact.

---

## 4. Pages

| Page | Purpose | Key content |
|---|---|---|
| **Home** | Hook + overview | Hero with promise, 3 pillars, short "how we work", proof, CTA |
| **Services** | What we sell | Detail for each pillar (see §5) |
| **Work** | Proof | 2–3 case studies (problem → approach → result); anonymize clients |
| **About** | Trust | Alejandro's background, approach, why "Disciplined Intelligence" |
| **Contact** | Conversion | Short form + email + LinkedIn. No clutter. |

Start with **Home only**. Don't build the other pages until Home is approved.

---

## 5. Services — three pillars

Group everything under three words: **Analytics · Automation · Optimization**

- **Analytics:** Power BI dashboards, reporting, data modelling, predictive/ML
  models, customer-survey (VoC) analytics.
- **Automation:** Excel-to-Power BI pipelines, Python ETL, Power Automate /
  Power Apps workflows, API integrations.
- **Optimization:** project management, process improvement, data governance.

Keep "AI" and "machine learning" low-key. Mention them in the details, not as headlines.

---

## 6. Brand

### Colours (from the brochure and business card)

| Role | Name | Hex | Use |
|---|---|---|---|
| Base / background | Mist Grey | `#E9EFED` | Main page background (~60%) |
| Surface | Card Grey | `#E1E9E6` | Cards, alternating sections |
| Primary | Prussian Blue | `#003153` | Headings, nav, footer, dark sections (~30%) |
| Accent | Teal | `#0A9396` | Buttons, links, highlights only (~10%) |
| Text on light | Prussian Blue | `#003153` | Body text can be a slightly lighter tint |
| Text on dark | Mist Grey | `#E9EFED` | Text on Prussian sections |

Rules:
- Teal is for **actions and emphasis only**. Never use it for large backgrounds.
- No gradients, no purple, no neon glows.
- Check contrast against WCAG AA, especially teal on grey.

### Logo
- Circular badge: Prussian-blue rhino, teal horn, Mist Grey ring.
- Files: `Plinary_Rhino_Logo.svg` (use the SVG on the web).
- The rhino stands for strength, focus and steady progress. It can show up once as a
  subtle motif. Don't put it everywhere, and no cartoon versions.

### Typography
- **Headings:** Fraunces (a serif with character, chosen earlier).
- **Body:** a clean, highly readable sans-serif that pairs with Fraunces
  (e.g., Inter is OK for body only, or pick something less default).
- Generous line height; body text 16–18px.

### Tone of voice
- Plain, confident, precise. Short sentences.
- Not corporate, not needy, no hype ("revolutionize", "unlock", "synergy").
- Talk about the client's problems, not Plinary's tools.

---

## 7. Look and feel

**Keywords:** calm, structured, precise, premium, human.

**Visual idea: "from chaos to order."** Use clean grids, aligned elements and a
lot of whitespace. Section transitions can suggest messy → organized
(for example, scattered dots settling into a grid in the hero).

**Do:**
- Strong typographic hierarchy, so the page works even without images
- Plenty of whitespace and consistent spacing scale
- Subtle, purposeful motion (fade/slide on scroll, ≤ 300ms)
- Real content, with sample data visuals that look like actual dashboards

**Avoid (AI-slop checklist):**
- Purple/blue gradients, glowing blobs, glassmorphism
- Generic stock photos of people pointing at laptops
- Cards inside cards, or identical icon + title + text boxes repeated forever
- Emoji as icons
- Bouncy or flashy animations
- Lorem ipsum left in production

---

## 8. Technical requirements

- **Stack:** static HTML/CSS/JS (keep it simple; no heavy framework needed yet).
- **Hosting:** Netlify. **Domain:** plinary.com. **Repo:** GitHub.
- **Responsive:** mobile first; test at 375px, 768px and 1440px.
- **Performance:** Lighthouse ≥ 90 on all categories; optimized images (WebP/SVG).
- **Accessibility:** WCAG AA, semantic HTML, alt text, keyboard navigation,
  visible focus states.
- **Security & privacy:** HTTPS only; no unnecessary trackers; contact form with
  spam protection (e.g., Netlify Forms + honeypot); a short privacy note on the
  contact page (Canadian PIPEDA-friendly).
- **SEO basics:** unique titles and meta descriptions, Open Graph image, favicon
  from the rhino logo.

---

## 9. Contact details

- Email: alejandro@plinary.com  *(confirm which address to show publicly)*
- LinkedIn: *(add URL)*
- Location line: "Niagara Falls, Ontario · Working with clients remotely"

---

## 10. How to work (instructions for Claude Code)

1. Read this brief and the existing site code first. Summarize what you'll keep and what you'll change.
2. Propose **one** aesthetic direction in a few lines, tied to §6–7, before coding.
3. Rebuild **Home** first. Stop and wait for review.
4. After each page: check it in a browser at the three breakpoints, screenshot it, and
   run through the §7 "Avoid" checklist.
5. Keep colours, fonts and spacing in CSS variables (design tokens) in one file.
6. Commit after each approved step with a clear message.