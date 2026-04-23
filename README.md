# new-resume

Personal portfolio / resume site for Edward Cahyadi.

## Stack

- Static HTML + CSS
- React 18 loaded from unpkg (CDN)
- JSX transpiled in-browser via `@babel/standalone` — no build step
- Custom canvas splash animation (constellation assembling into an "E")

## Structure

```
index.html           # entry point + splash animation
src/
  app.jsx            # main app
  bg_particles.jsx   # background particle system
  tools.jsx          # UI tools / edit mode
  data.js            # resume content
  styles.css         # all styling
screenshots/         # design iterations (not used at runtime)
```

## Run locally

The site must be served over HTTP (not `file://`) so the JSX scripts load correctly:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Deploy to Vercel

No build step. Deploy as a static site:

```bash
npm i -g vercel
vercel         # preview
vercel --prod  # production
```

When prompted:
- Framework: **Other**
- Build command: *(leave empty)*
- Output directory: `./`

Or import the repo from the Vercel dashboard with the same settings.

## Notes

- Cache-busting is done via `?v=N` query strings on script/style tags in `index.html` — bump these when shipping changes.
- `index.html` contains `/*EDITMODE-BEGIN*/ ... /*EDITMODE-END*/` markers used by an external editor tool to rewrite the tweaks block in place.
- In-browser Babel is slow on first paint. For production-grade performance, precompile `src/*.jsx` with esbuild/vite and drop the `@babel/standalone` script tag.
