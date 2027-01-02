<div align="center">

# 🛡️ AJVAD N.
### Cybersecurity Analyst & Bug Bounty Hunter

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-2dd4bf?style=for-the-badge&logo=vercel&logoColor=black)](https://portfolio-ajvad-n.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Ajvadn-white?style=for-the-badge&logo=github&logoColor=black)](https://github.com/Ajvadn)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077b5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ajvad-n/)
[![Email](https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ajvadn0@gmail.com)

[![Com Olho](https://img.shields.io/badge/Com_Olho-Profile-5c5cff?style=for-the-badge)](https://cyber.comolho.com/researcher/profile/ajvad-n/)
[![Bugcrowd](https://img.shields.io/badge/Bugcrowd-Profile-f26f22?style=for-the-badge)](https://bugcrowd.com/h/ajvadn)

### 🌐 [Live Site](https://portfolio-ajvad-n.vercel.app)

<p align="center">
  <img src="public/favicon.svg" width="100" alt="AJVAD N. logo" />
</p>

**"Securing the digital frontier, one vulnerability at a time."**

A dark, terminal-styled portfolio showcasing bug bounty work, Hall of Fame recognitions, security tools, and certifications.

</div>

---

## ⚡ Highlights

- **14+ confirmed findings** and **9× Hall of Fame** recognition across Com Olho and Bugcrowd:
  - **Com Olho profile:** Global Rank 74 · #3 in Kerala · Top 1% · 88 reports · 64.79% acceptance
  - **Com Olho:** IndiGo, Omega Healthcare Management Services, PayU, Maruti Suzuki India Limited, Max Healthcare, Sai Life Sciences, Nykaa
  - **Bugcrowd:** NASA Vulnerability Disclosure Program, Home Depot Vulnerability Disclosure Engagement
- **Com Olho spotlight:** Featured on LinkedIn as one of the **Top 3 Researchers (Kerala)** at **Rank #3** ([view post](https://www.linkedin.com/posts/com-olho_ethicalhacking-bugbounty-cybersecurity-activity-7512786486048485376-XK1b))
- **Confirmed bounties:** ₹xxxxx across 6 confirmed payouts (₹0 pending · median payout 92d 12h) — 2× PayU, 2× Omega Healthcare, Maruti Suzuki, Nykaa
- **Bugcrowd badges:** Hall of Fame · Submission Shogun Level 3 · Bounty Bee Level 2
- **NCIIPC acknowledgment** for 2 vulnerabilities in Indian Government websites
- **Certifications:** EC-Council Certified Ethical Hacker (CEH, Aug 2025) · Google Cybersecurity Certificate (Dec 2025)

## 📸 Screenshots

<div align="center">
  <img src="public/screenshots/desktop.png" alt="Desktop Preview" width="800" style="border-radius: 10px; border: 1px solid #333;" />
  <p><i>Desktop View</i></p>
  <br />
  <img src="public/screenshots/mobile.png" alt="Mobile Preview" width="300" style="border-radius: 10px; border: 1px solid #333;" />
  <p><i>Mobile View</i></p>
</div>

## 🛠️ Tech Stack

- **Static site:** root [`index.html`](index.html) with inline CSS and vanilla JavaScript (no build step), plus [`case-studies/index.html`](case-studies/index.html)
- **Assets:** self-hosted fonts in `public/fonts/`, images and PDFs in `public/`
- **Hosting:** [Vercel](https://vercel.com) static deployment (`vercel.json`) — the live deploy target

> The `src/` directory contains legacy Astro/React sources that are **not** used by the current deployment. All live content, styles, and scripts are in `index.html`.

## 📂 Project Structure

```text
/
├── index.html              # Live single-page portfolio (inline CSS + JS)
├── case-studies/
│   └── index.html          # Non-sensitive case studies page
├── favicon.ico             # Browser fallback icon
├── robots.txt              # Crawler rules
├── sitemap.xml             # Sitemap (homepage + case studies)
├── public/
│   ├── favicon.svg
│   ├── fonts/
│   ├── images/             # Profile photo, proof screenshots, OG image, app icon
│   ├── docs/               # Certificates & resume PDFs
│   └── screenshots/        # README previews
├── src/                    # Legacy Astro sources (unused by current deploy)
├── .vercelignore           # Keeps internal repo files out of the deployment
└── vercel.json
```

## 🚀 Local Preview

No build step is required:

```bash
python -m http.server 8123
# or
npx serve .
```

Then open [http://localhost:8123/](http://localhost:8123/).

## ✏️ Editing

Page copy, design tokens, and scripts all live in `index.html`:

1. **Hero** — name, positioning line, stats, CTA buttons
2. **Selected Work** — compact non-sensitive impact strip linked to verified proof
3. **About** — interactive terminal (`help` lists commands)
4. **Experience / Education**
5. **Achievements** — Hall of Fame grid, confirmed bounty payouts, and lightbox proof screenshots
6. **Projects / Certifications / Contact**

When adding a new Hall of Fame entry, keep facts tied to a public source (Com Olho or Bugcrowd) and update the count consistently across the hero badge, stats, meta tags, JSON-LD, and terminal `achievements` output.

## 🔎 SEO & Indexing

- `index.html` and `case-studies/index.html` include unique titles/descriptions, canonical URLs, Open Graph/Twitter tags, and JSON-LD.
- `robots.txt` allows crawling and points to `https://portfolio-ajvad-n.vercel.app/sitemap.xml`.
- `sitemap.xml` lists both pages; update the `lastmod` date when content changes.
- **Google Search Console:** verify the site property, submit the sitemap URL, and use **Request Indexing** for `/` and `/case-studies/`.
- Keep public backlinks pointing to the site from LinkedIn, GitHub, Bugcrowd, Com Olho, and Instagram profiles.

## 📄 License

No license file is currently included in this repository. Please contact me before reusing the content or design.

---

<div align="center">
  <p>Designed &amp; Built with 💻 by <b>Ajvad N.</b></p>
  <p><i>© 2026 All Rights Reserved</i></p>
</div>
