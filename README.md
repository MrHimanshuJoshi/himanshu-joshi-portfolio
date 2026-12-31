# Himanshu Joshi — Liquid Glass Personal Portfolio

A completely **static**, Apple VisionOS / Liquid Glass-inspired personal portfolio website built exclusively with **HTML5**, **CSS3**, **Tailwind CSS (Play CDN)**, **Google Fonts**, and **inline Lucide SVG icons**.

> Zero JavaScript frameworks. Zero backend. Zero build tools. Works directly from `index.html` and deploys straight to GitHub Pages.

## Live Target URL

- **GitHub Pages:** `https://mrhimanshujoshi.github.io/`
- **GitHub Profile:** `https://github.com/MrHimanshuJoshi`
- **LinkedIn Profile:** `https://www.linkedin.com/in/himanshu-joshi-1a0827150/`

## Tech Stack

- **HTML5** — Semantic structure, accessible landmarks, SEO metadata, Open Graph tags, JSON-LD `Person` schema
- **CSS3 (`css/style.css`)** — Liquid Glass backdrop blur, masked gradient rim borders, specular sheen reflections, ambient glowing orbs, pure-CSS mobile drawer (`checkbox` hack), timeline rails, roadmap connectors, and `prefers-reduced-motion` support
- **Tailwind CSS (Play CDN)** — Responsive layout utilities without requiring Node.js or a build step
- **Google Fonts** — `Plus Jakarta Sans`, `Inter`, and `JetBrains Mono`
- **Lucide Icons** — Crisp inline SVG icons (no external icon script needed)

## Project Structure

```text
portfolio/
├── index.html                    # Main static portfolio page
├── css/
│   └── style.css                 # Liquid Glass styling, animations & responsive CSS
├── assets/
│   ├── images/
│   │   ├── project-insurance.jpg     # VisionOS-style glass UI artwork
│   │   ├── project-ai-doc.jpg        # VisionOS-style RAG artwork
│   │   └── project-task-platform.jpg # VisionOS-style Kanban artwork
│   ├── icons/
│   │   └── hj-mark.svg           # Monogram brand mark
│   └── resume.pdf                # Placeholder resume PDF (replace with final resume)
├── favicon.svg                   # Custom HJ monogram favicon
├── robots.txt                    # Search engine crawling directive
├── sitemap.xml                   # XML sitemap for GitHub Pages URL
└── README.md                     # Documentation & deployment guide
```

## Before You Publish — Quick Customization Checklist

Update these explicit placeholders so all details are accurate and verified:

1. **Email Address (`index.html`)**
   - Replace `[Add actual email address]` inside the Contact section.
   - Replace both `mailto:your-email@example.com` links (Contact section + Footer) with your real email address.
2. **Professional Experience (`index.html`)**
   - Replace `[Company Name]` and `[Start Date] – Present` in the current role.
   - Replace `[Previous Designation]`, `[Previous Company]`, and `[Start] – [End]` with your verified employment history (or duplicate/remove entries as needed).
3. **Projects (`index.html`)**
   - Update `View Project` and `GitHub` links on each project card once live demos or public repositories are ready.
   - Update the `Conceptual Showcase` / `Prototype Concept` badges as projects ship.
4. **Resume (`assets/resume.pdf`)**
   - Replace `assets/resume.pdf` with your actual exported PDF resume (keep the filename `resume.pdf` so the Download Resume button keeps working).

## Preview Locally

Since this is a pure static site, you can open `index.html` directly in any modern browser (Chrome, Edge, Safari, Firefox).

## Deploy to GitHub Pages (`mrhimanshujoshi.github.io`)

### Option A: Upload via GitHub Web UI

1. Sign in to GitHub as `MrHimanshuJoshi`.
2. Create a **new public repository** named exactly:
   ```text
   mrhimanshujoshi.github.io
   ```
3. Click **Add file → Upload files**.
4. Drag and drop the **contents** of the `portfolio/` folder so `index.html` sits at the **repository root** (alongside `css/`, `assets/`, `favicon.svg`, `robots.txt`, `sitemap.xml`, and `README.md`).
5. Click **Commit changes**.

### Option B: Push via Git CLI

```bash
cd portfolio
git init
git branch -M main
git add .
git commit -m "Initial Liquid Glass static portfolio"
git remote add origin https://github.com/MrHimanshuJoshi/mrhimanshujoshi.github.io.git
git push -u origin main
```

### Enable GitHub Pages

1. Open your repository on GitHub: `https://github.com/MrHimanshuJoshi/mrhimanshujoshi.github.io`.
2. Go to **Settings → Pages** in the left sidebar.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait 1–2 minutes for GitHub Pages to publish.

### Verify Deployment

1. Visit `https://mrhimanshujoshi.github.io/`.
2. Confirm:
   - Floating glass navigation links scroll smoothly to each section.
   - Mobile hamburger menu opens and closes cleanly on narrow screens.
   - All three project images inside `assets/images/` load properly.
   - `Download Resume` downloads `assets/resume.pdf`.
   - External links open LinkedIn and GitHub in a new tab.
   - Favicon renders in the browser tab.
   - `https://mrhimanshujoshi.github.io/robots.txt` and `sitemap.xml` are accessible.
   - Check social preview tags with the LinkedIn Post Inspector or Open Graph debugger if desired.

## License

Personal portfolio content © Himanshu Joshi.
