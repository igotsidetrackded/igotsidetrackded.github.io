# www.schauermayhew.com

Personal hub and portfolio site for Bryan Schauer and Addam Mayhew, built with Astro and Tailwind CSS.

## 🛠 Tech Stack

- **Framework**: [Astro v7](https://astro.build/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) via `@tailwindcss/vite`
- **Hosting**: GitHub Pages
- **Automation**: GitHub Actions (`.github/workflows/deploy.yml`)
- **Custom Domain**: `www.schauermayhew.com` (configured via `public/CNAME`)

---

## 🚀 Local Development

### Prerequisites

- Node.js (`>=22.0.0`; `v22.23.4` used in GitHub Actions)
- `npm`

### Setup

1. **Clone the repository**:

   ```bash
   git clone https://github.com/igotsidetrackded/igotsidetrackded.github.io.git
   cd igotsidetrackded.github.io
   ```

2. **Install dependencies**:

   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

### Available Scripts

- `npm run dev` — Start the Astro dev server on `0.0.0.0:3000`
- `npm run build` — Build the production static site to `dist/`
- `npm run preview` — Preview the production build locally on port `3000`
- `npm run lint` — Run `astro check` diagnostics
- `npm run format` / `npm run format:check` — Format or verify formatting with Prettier
- `npm run generate:pdf` — Export `/resume` to `public/Bryan_Schauer_Resume.pdf` via Puppeteer (gitignored)

---

## 📂 Project Structure & Routes

```text
.
├── AGENTS.md
├── astro.config.mjs
├── package.json
├── public
│   ├── assets
│   │   └── interior
│   │       ├── addam_avatar.jpg
│   │       └── kitchen_cad_ai_gen.png
│   ├── CNAME
│   ├── favicon.png
│   └── robots.txt
├── README.md
├── scripts
│   ├── generate-pdf.mjs
│   └── node-version-shim.cjs
├── src
│   ├── assets
│   │   └── photography
│   │       ├── arch.jpg
│   │       ├── artsy.jpg
│   │       ├── bryan_avatar.jpg
│   │       ├── bw.jpg
│   │       ├── nature.jpg
│   │       └── portfolio_hero.jpg
│   ├── components
│   │   └── Navbar.astro
│   ├── layouts
│   │   └── Layout.astro
│   ├── pages
│   │   ├── 2027.astro
│   │   ├── about.astro
│   │   ├── alm-portfolio.astro
│   │   ├── contact.astro
│   │   ├── index.astro
│   │   ├── interior.astro
│   │   ├── photo.astro
│   │   └── resume.astro
│   └── styles
│       └── global.css
└── tsconfig.json
```

### Site Routes

- **`/`**: Home page detailing DevSecOps work, interests, and featured photography.
- **`/about/`**: About Schauer-Mayhew designs (SMd.), Addam, and Bry.
- **`/photo/`**: Photography galleries and social links.
- **`/interior/`**: Interior design services overview and link to the portfolio deck.
- **`/alm-portfolio/`**: Addam Mayhew's interior design portfolio slide deck and showcase.
- **`/contact/`**: Direct contact details and Formspree contact form.
- **`/resume/`**: Bryan Schauer's print-ready DevSecOps resumé (also exportable via `npm run generate:pdf`).
- **`/2027/`**: Interactive "27 for 2027" checklist synced via GitHub Gist (`goals-2027.json`) and excluded from `sitemap-index.xml`.
- **Legacy Redirect**: `/bry-resume` redirects to `/resume` in `astro.config.mjs` to preserve the old resume URL.

---

## 🎨 Styling & SEO

- **Tailwind CSS v4** is configured via `@tailwindcss/vite` and imported in `src/styles/global.css` (`@import "tailwindcss";`) through `src/layouts/Layout.astro`.
- **Sitemap & Crawlers**: `@astrojs/sitemap` generates `sitemap-index.xml` at build time (filtering out `/2027/`), paired with `public/robots.txt`.

---

## 📦 Building & Deployment

### Manual Build Test

To verify the site compiles cleanly before pushing:

```bash
npm run build
```

The output will be generated in the `dist/` directory.

### Automatic Deployment

Deployments are fully automated with GitHub Actions:

1. Any push to `main` (or manual workflow dispatch) triggers `.github/workflows/deploy.yml`.
2. Astro builds the production files into `dist/`.
3. GitHub Pages deploys the bundle automatically to `www.schauermayhew.com`.

> **Note**: Ensure the repository deployment source under **Settings > Pages** is set to **GitHub Actions**.
