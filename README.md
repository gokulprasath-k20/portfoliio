# Sarath Kumar.M — Portfolio

Personal portfolio website for **Sarath Kumar.M** (*Software Developer & Data Analyst*), built with a futuristic cyber-interface design system, smooth scroll choreography, interactive terminal (`SARATH.EXE`), procedural Web Audio API sound effects, and Formspree contact integration.

---

## Tech Stack

- **Framework:** Next.js 16 (App Router) & React 19
- **Language:** TypeScript (`strict: true`)
- **Styling:** Tailwind CSS v4 (`@theme` tokens in `src/styles/globals.css`)
- **Motion:** GSAP + ScrollTrigger, `@gsap/react`, Lenis (desktop smooth scroll; native scroll preserved on touch/mobile and `prefers-reduced-motion: reduce`)
- **Icons & Fonts:** `lucide-react`, self-hosted `Space Grotesk` & `JetBrains Mono` via `next/font/local`
- **Audio:** Procedural Web Audio API sound engine (`src/lib/soundEngine.ts`, disabled by default, no autoplay)
- **Contact Form:** Formspree (`NEXT_PUBLIC_FORMSPREE_ENDPOINT` client direct or `/api/contact` server runtime relay)
- **Testing:** Playwright (`@playwright/test`)

---

## Folder Structure

```text
.
├── .env.example
├── next.config.ts
├── package.json
├── playwright.config.ts
├── tsconfig.json
├── public/
│   ├── og-image.svg
│   └── images/
│       ├── profile-placeholder.svg
│       └── projects/
│           ├── crop-recommendation-placeholder.svg
│           └── car-price-prediction-placeholder.svg
├── src/
│   ├── animations/
│   │   ├── gsapConfig.ts          # GSAP + ScrollTrigger registration & motion defaults
│   │   └── scrollEffects.ts       # Reduced-motion-safe scroll choreography
│   ├── app/
│   │   ├── api/contact/route.ts   # Runtime Formspree relay with explicit 503 if unconfigured
│   │   ├── fonts/                 # Self-hosted Space Grotesk & JetBrains Mono .woff2
│   │   ├── icon.svg               # App Router SVG favicon
│   │   ├── layout.tsx             # Root metadata, fonts, SoundProvider, SmoothScrollProvider
│   │   ├── page.tsx               # Main portfolio page wrapped in MotionOrchestrator
│   │   ├── robots.ts              # Dynamic robots.txt metadata route
│   │   └── sitemap.ts             # Dynamic sitemap.xml metadata route
│   ├── components/
│   │   ├── interactive/           # CustomCursor, CyberBackground, MagneticButton, TerminalExe
│   │   ├── layout/                # Footer, MotionOrchestrator, Navbar, ScrollProgress
│   │   └── sections/              # Hero, About, Skills, Projects, ProjectDetailModal, Journey, Achievements, Contact
│   ├── data/
│   │   └── portfolio.ts           # Single source of truth for all personal, academic, project & link data
│   ├── hooks/                     # useFinePointer, useLenis, useReducedMotion, useSound
│   ├── lib/                       # soundEngine, terminalCommands, utils, validation
│   └── styles/
│       └── globals.css            # Cyber-interface design tokens & reduced-motion rules
└── tests/
    └── e2e/                       # Playwright E2E test suite
```

---

## Local Development

### Prerequisites

- **Node.js** 20+ (LTS recommended)
- **npm** 10+

### Setup & Commands

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Create `.env.local` from `.env.example`:**

   ```bash
   # macOS / Linux
   cp .env.example .env.local
   ```

   ```powershell
   # Windows PowerShell
   Copy-Item .env.example .env.local
   ```

3. **Run the development server:**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000).

4. **Verification & production commands:**

   | Command | Purpose |
   | --- | --- |
   | `npm run typecheck` | Run TypeScript typechecking (`tsc --noEmit`) |
   | `npm run lint` | Run ESLint (`eslint .`) including Next.js Core Web Vitals & React Hooks rules |
   | `npm run build` | Build production bundle (`next build`) |
   | `npm run start` | Serve the production build locally (`next start`) |
   | `npm run test:e2e` | Run Playwright end-to-end tests (`playwright test`) |

---

## Formspree & Environment Variables Configuration

The portfolio contact form (`src/components/sections/ContactSection.tsx`) validates `name`, `email`, `subject`, and `message` (`src/lib/validation.ts`) and integrates with Formspree using two complementary environment variables defined in `.env.example`:

| Variable | Scope | Behavior |
| --- | --- | --- |
| `NEXT_PUBLIC_FORMSPREE_ENDPOINT` | Client (inlined at build time) | Set to your Formspree form URL (e.g. `https://formspree.io/f/abcdefgh`). When configured with a non-placeholder URL, the browser submits JSON directly to Formspree. **Requires a rebuild/redeploy whenever changed.** |
| `FORMSPREE_ENDPOINT` | Server runtime (`POST /api/contact`) | Optional server-side endpoint checked on every request by `src/app/api/contact/route.ts` whenever `NEXT_PUBLIC_FORMSPREE_ENDPOINT` is unset or still uses a placeholder marker. |
| `NEXT_PUBLIC_SITE_URL` | SEO metadata (optional) | Canonical production URL used for `metadataBase`, `robots.txt`, and `sitemap.xml` (defaults to `https://sarathkumarm.vercel.app`). |

### Unconfigured / Error Behavior

- `src/lib/validation.ts` rejects empty values and placeholder strings such as `your-form-id` or `example.com`.
- If neither `NEXT_PUBLIC_FORMSPREE_ENDPOINT` nor `FORMSPREE_ENDPOINT` is configured with a real endpoint, `POST /api/contact` returns **HTTP `503`** (`code: "UNCONFIGURED"`), and the UI displays an explicit error banner with a direct `mailto:sarathkumarm478@gmail.com` fallback.
- The contact form **never** displays a fake success state on unconfigured or failed submissions.

---

## Step-by-Step Vercel Deployment

1. **Push your repository to GitHub:**
   - Ensure `.env` and `.env*.local` are not committed (already listed in `.gitignore`).
2. **Import the project in Vercel:**
   - Go to [vercel.com/new](https://vercel.com/new) and select your GitHub repository.
   - Confirm **Framework Preset** is **Next.js** (uses `npm run build` and `.next` output automatically).
3. **Configure Environment Variables in Vercel:**
   - Open **Project Settings → Environment Variables**.
   - Add `NEXT_PUBLIC_FORMSPREE_ENDPOINT` with your live Formspree URL (e.g. `https://formspree.io/f/<your-form-id>`), and optionally `FORMSPREE_ENDPOINT` with the same URL for server relay fallback.
   - Optionally add `NEXT_PUBLIC_SITE_URL` set to your production domain (e.g. `https://your-portfolio.vercel.app`) for canonical SEO tags, `robots.txt`, and `sitemap.xml`.
4. **Deploy (and redeploy after `NEXT_PUBLIC_*` edits):**
   - Trigger **Deploy**.
   - Note: Because `NEXT_PUBLIC_FORMSPREE_ENDPOINT` and `NEXT_PUBLIC_SITE_URL` are inlined at build time by Next.js, any change to `NEXT_PUBLIC_*` variables in the Vercel dashboard requires triggering a fresh **Redeploy**.
5. **Post-deploy verification:**
   - Check `/robots.txt`, `/sitemap.xml`, and `/og-image.svg` resolve with HTTP `200`.
   - Submit a test message through the **Contact** section and confirm delivery in your Formspree dashboard.

---

## Editable Placeholder Assets & Data Checklist

All portfolio content lives in **`src/data/portfolio.ts`** (mirrored by `PLACEHOLDER_GUIDE`). Replace the placeholder items below before publishing:

1. **Profile Photo (`PROFILE_PHOTO` in `src/data/portfolio.ts` & `public/images/`)**
   - Current asset: `public/images/profile-placeholder.svg`
   - Supply an `800x960px` portrait image (`.webp` or `.jpg`, e.g., `public/images/profile.webp`).
   - Update `PROFILE_PHOTO.src`, `PROFILE_PHOTO.alt`, and set `PROFILE_PHOTO.isPlaceholder` to `false`.

2. **Project 01: Crop Recommendation System (`PROJECTS[0]` in `src/data/portfolio.ts` & `public/images/projects/`)**
   - Replace `[Editable Placeholder]` text for: `overview`, `problemStatement`, `solution`, `keyFeatures`, `technologiesUsed`, and `contribution`.
   - Replace `public/images/projects/crop-recommendation-placeholder.svg` with a real `1200x750` project screenshot (and update `screenshot.src` / `screenshot.alt`).
   - Set `screenshot.isPlaceholder` and `isPlaceholderDetails` to `false`.
   - Supply verified `githubUrl` and `liveDemoUrl` (if deployed).

3. **Project 02: Car Price Prediction System (`PROJECTS[1]` in `src/data/portfolio.ts` & `public/images/projects/`)**
   - Replace `[Editable Placeholder]` text for: `overview`, `problemStatement`, `solution`, `keyFeatures`, `technologiesUsed`, and `contribution`.
   - Replace `public/images/projects/car-price-prediction-placeholder.svg` with a real `1200x750` project screenshot (and update `screenshot.src` / `screenshot.alt`).
   - Set `screenshot.isPlaceholder` and `isPlaceholderDetails` to `false`.
   - Supply verified `githubUrl` and `liveDemoUrl` (if deployed).

4. **Formspree Endpoint & Site URL (`.env.local` / Vercel Environment Variables)**
   - Create a Formspree form at [formspree.io](https://formspree.io/) and set `NEXT_PUBLIC_FORMSPREE_ENDPOINT` (and/or `FORMSPREE_ENDPOINT`).
   - Set `NEXT_PUBLIC_SITE_URL` if deploying to a custom domain or custom `.vercel.app` subdomain.
#   p o r t f o l i i o  
 