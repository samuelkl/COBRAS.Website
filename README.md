# COBRAS.Website (test build)

Dummy / test website for **COBRAS – Circular On-site Building with Robotic Assembly Swarms**
(ICD, University of Stuttgart · Horizon Europe – EIC Pathfinder · 2026–2029 · grant 101306498).

Not for publication: `robots: noindex`, and every unverified string is visibly marked
`PLACEHOLDER` / `TO CONFIRM`. Verified facts live in `src/content/site.ts` and come only from the
[ICD project page](https://www.icd.uni-stuttgart.de/research/research-projects/cobras/).
Design source: Miro board "COBRAS Website Design" (frames 04 IA, 05 Wireframes, 07 Design system, 08 Backend, V2 Nodes + lines).

## Run

```bash
npm ci
npm run dev        # http://localhost:3000
npm run build      # static export -> out/
npm test           # Playwright smoke tests (serves out/ on :4174)
npx serve out      # or any static server, e.g. python3 -m http.server -d out
```

Hosting under a sub-path (e.g. GitHub Pages project site): `NEXT_PUBLIC_BASE_PATH=/COBRAS.Website npm run build`.

## Stack and why ("Vercel UI" as the backbone)

| Option looked at | Verdict |
| --- | --- |
| **Geist design system** (vercel.com/geist) | Used for the *look*: Geist Sans / Geist Mono via the official [`geist`](https://www.npmjs.com/package/geist) font package (OFL, self-hosted, no Google Fonts call at build or runtime), plus Geist's grid-line, high-contrast aesthetic. Geist's React components ship as `@vercel/geistcn`, which is **not on the public npm registry** (404, Nov 2026), so they can't be a dependency. |
| **shadcn/ui** | Used for *components* (`button`, `card`, `badge`; style `base-nova` on Base UI). Code is copied into `src/components/ui`, so there is no vendor lock-in and it themes through CSS variables. It's the same component approach Vercel's v0 generates. |
| **v0 / Next.js templates** | Not used as a starting point: they are marketing/SaaS templates that would need more deleting than building. We started from plain `create-next-app` (Next.js 16, App Router, TypeScript, Tailwind v4) instead, which is what those templates sit on anyway. |
| **Next.js `output: "export"`** | Pure static HTML/CSS/JS in `out/`, so the site can run on uni (TIK) hosting or GitHub Pages without a Node server. This matches option B (self-built) in board frame 08. |
| **three.js + React Three Fiber** | 3D WebGL hero. No drei / postprocessing, to keep the bundle small. |

Visual language: the COBRAS.Logo generator (Snakey) — stark mono black/white, 1px hairline rules, boxed buttons, a top bar split into equal columns of uppercase monospaced labels, and a light/dark toggle. Colours follow that app (`#fff`/`#111` on light, `#000`/`#f2f2f2` on dark) via CSS variables in `src/app/globals.css`. Ultramarine is kept as a token but is not used as a fill. Type: Geist Sans for titles and body, Geist Mono for chrome (nav, labels, buttons, footer). The official brand token file (`cobras-brand`) is unchanged; this is a site restyle.

## Structure

```
src/
  app/
    layout.tsx            fonts, dark theme, skip link, noindex
    page.tsx              single-page slider: hero + 01 Vision … 07 Contact + footer
    imprint|privacy|accessibility/page.tsx   placeholder legal pages (one template)
    globals.css           Tailwind v4 + Snakey mono tokens + scroll-snap + node-grid
  components/
    hero/hero.tsx         sticky hero, scroll progress, WebGL/reduced-motion detection
    hero/hero-scene.tsx   R3F scene: instanced nodes + struts that assemble on scroll
    hero/space-frame.ts   square-on-square space-frame generator + assembly order
    hero/static-frame.tsx SVG fallback (SSR / no WebGL)
    section.tsx           section shell + node-and-strut connector divider
    site-nav.tsx          hairline column nav + light/dark toggle
    site-footer.tsx       STACK-style footer: links, Cross mark, official EU emblem + disclaimer
    page-slider.tsx       scroll-snap, 01/09 indicator, keyboard jump
    partner-graph.tsx     consortium as a node graph
    placeholder.tsx       visible PLACEHOLDER / TO CONFIRM marker
    ui/                   shadcn components
  content/site.ts         all copy; verified vs placeholder annotated
screenshots/              headless Chrome captures (desktop 1440×900, mobile 390×844)
```

## Logo

The COBRAS Cross mark (draft) is in `public/brand/`: the wordmark and C mark, each as `-dark` (white ink, for dark backgrounds) and `-light` (black ink, for paper). It is used in the nav (wordmark), footer (C mark) and favicon (C mark, light or dark following the browser's colour scheme). To swap it, change the paths in **`src/content/brand.ts`**, which is the only place they're set. Keep it mono and never recolour it to the Ultra accent. The SVGs are embedded with `<img>` because the wordmark has nested `<svg>`s.

## Hero behaviour

- A 6×6 space frame (85 nodes, 288 struts) builds outward from one corner. About 30% is pre-built, and the rest assembles as you scroll through the 170svh sticky hero. Nodes and struts are mono ink. Drag to orbit (constrained; vertical touch still scrolls). **Reset view** restores the initial angle. Hovering or clicking a node highlights it and updates a status line. The Canvas is lazy-mounted behind the SVG lattice until WebGL is ready; DPR is capped at 1.5. The home page is a CSS scroll-snap slider (mandatory, or proximity when a slide is taller than the viewport, including the hero); a 01/09 indicator and arrow/Page keys jump between slides.
- `prefers-reduced-motion: reduce` renders the finished structure once (`frameloop="demand"`), with no rotation or smooth scrolling.
- No WebGL, and before hydration: a static SVG lattice.

## Before launch (open items)

- Exact disclaimer wording (EISMEA toolkit / Grant Agreement). Official emblem is in `public/eu/`.
- Partner roles, work-package copy, team portraits, contact email, news items
- Logo: COBRAS Cross mark (draft, not locked) and tagline approval
- Imprint / Privacy / Accessibility content from uni legal / DPO
- Phase 2: 3D model viewer, news index, deliverables, newsletter, CMS (see board frame 08)


## Agent skills

Project-local instruction skills live in `.agents/skills/` (see `skills-lock.json`). They are reference files for agents, not runtime npm packages.
