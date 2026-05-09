# SignCraft 3D — Premium Signage Website

A luxury 3D website for a banner, hoarding & lettering business.
Built with **SvelteKit · Threlte · Theatre.js · Spline**.

---

## 🛠 Tech Stack

| Tool | Role |
|------|------|
| **SvelteKit** | Full-stack Svelte framework (routing, SSR) |
| **Threlte** | Svelte-native Three.js component library (3D scene) |
| **Theatre.js** | Timeline-based animation sequencer (camera & object motion) |
| **Spline** | Cloud 3D design tool — optional embed for hero scene |
| **GSAP** | Supplementary scroll-triggered animations |

> **Peachweb.io note:** If you're using Peachweb as your hosting/deployment
> platform, export the SvelteKit build (`npm run build`) and follow Peachweb's
> static site or Node.js deployment docs to host the `build/` folder.
> Alternatively, the project is plug-and-play on **Vercel** or **Netlify**.

---

## 🚀 Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start dev server
npm run dev
# → Open http://localhost:5173
```

---

## 📁 Project Structure

```
signcraft-3d/
├── src/
│   ├── app.html              # Root HTML (Google Fonts loaded here)
│   ├── app.css               # Global design tokens & typography
│   ├── routes/
│   │   ├── +layout.svelte    # Navbar + Footer wrapper
│   │   └── +page.svelte      # Page assembles all sections
│   └── lib/
│       ├── components/
│       │   ├── Navbar.svelte
│       │   ├── Hero.svelte       ← toggle Threlte vs Spline here
│       │   ├── Services.svelte
│       │   ├── WhyUs.svelte
│       │   ├── Portfolio.svelte
│       │   └── Contact.svelte
│       ├── three/
│       │   └── HeroScene.svelte  ← Threlte 3D scene + Theatre.js
│       └── theatre/
│           └── project.ts        ← Theatre.js singleton
├── theatre/
│   └── state.json            ← Exported Theatre.js animation state
└── static/
    └── portfolio/            ← Add your project photos here
```

---

## 🎨 Design System

All colors and spacing live in `src/app.css` as CSS variables:

```css
--white:       #FAFAF7   /* background */
--gold:        #C19A2E   /* primary accent */
--gold-light:  #E8C96A   /* highlights */
--gold-dark:   #8B6910   /* deep accents */
--ink:         #1A1712   /* text */
--cream:       #F3EAD3   /* subtle tinted backgrounds */

--font-display: 'Cormorant Garant'  /* headings */
--font-body:    'DM Sans'           /* body text */
```

---

## 🌐 Spline Integration (Optional)

1. Design your 3D scene on [spline.design](https://spline.design)
2. Export → **"Publish"** → copy the `.splinecode` URL
3. Open `src/lib/components/Hero.svelte`
4. Set `useSpline = true` and paste your URL into `SPLINE_URL`

```svelte
let useSpline = true;
const SPLINE_URL = 'https://prod.spline.design/YOUR_SCENE_ID/scene.splinecode';
```

The Spline viewer web component is already loaded via `@splinetool/runtime`.

---

## 🎬 Theatre.js Animation Editor

Theatre.js lets you record cinematic camera moves and object animations
with a visual timeline — no code needed after setup.

### Open the Studio (dev only)

1. Open `src/lib/theatre/project.ts`
2. Uncomment the two Studio lines:
   ```ts
   import studio from '@theatre/studio';
   studio.initialize();
   ```
3. Run `npm run dev` — a floating panel appears in the browser
4. Click **"+ New sequence"** on the Hero Scene sheet
5. Drag the timeline, move camera/sign objects → keyframes record
6. Click **"Export"** (top-right) → save as `theatre/state.json`
7. Re-comment the Studio import before building for production

### What's animated by default

| Object | Property | Motion |
|--------|----------|--------|
| Camera | position.x | Subtle left/right drift (0 → 1.5 → 0 over 8s) |
| Sign Board | rotation.y | Gentle sway (−0.3 → 0.3 → −0.3 rad) |

---

## 🖼 Adding Portfolio Photos

1. Put images in `/static/portfolio/` named `01.jpg`, `02.jpg`, etc.
2. In `Portfolio.svelte`, replace the placeholder `<div>` with:
   ```svelte
   <img src={p.src} alt={p.title} loading="lazy" />
   ```

---

## 📬 Contact Form

The form is wired up to a submit handler in `Contact.svelte`.
Replace the mock `setTimeout` with a real API call:

**Formspree (easiest):**
```ts
const res = await fetch('https://formspree.io/f/YOUR_ID', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(form),
});
```

**EmailJS / Nodemailer / any backend** — the `form` object is a plain JS
object with `{ name, company, service, message, phone }`.

---

## 🏗 Build & Deploy

```bash
# Production build
npm run build

# Preview production build locally
npm run preview
```

The `build/` folder is a standard Node.js server.
For **static hosting** (Vercel, Netlify, Peachweb static), change the adapter:

```js
// svelte.config.js
import adapter from '@sveltejs/adapter-static';
// ...
```

```bash
npm install -D @sveltejs/adapter-static
```

---

## ✅ Customise Checklist

- [ ] Replace `SignCraft` with your friend's brand name everywhere
- [ ] Update phone / email / address in `Navbar.svelte`, `Contact.svelte`, `+layout.svelte`
- [ ] Add real portfolio photos to `/static/portfolio/`
- [ ] Connect Spline 3D scene URL or customise the Threlte scene
- [ ] Wire contact form to Formspree / EmailJS
- [ ] Record Theatre.js animation keyframes in Studio
- [ ] Deploy to Vercel / Netlify / Peachweb

---

Built with ♥  and gold.
