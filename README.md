# ORBIT website

Standalone landing page for ORBIT (static HTML/CSS — no build step).

## Preview locally

Serve the folder with any static server, e.g.:

```powershell
cd C:\Users\2_D\ODINP_ROJECT\weborbitsite
python -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` in a browser (the download button works either way).

## Files

- `index.html` / `style.css` — the page
- `assets/images/orbit_logo.png` — ORBIT logo
- `downloads/ORBIT-Setup-1.0.0.exe` — the Windows installer the download buttons point to

## Refreshing the installer after rebuilding ORBIT

```powershell
Copy-Item C:\Users\2_D\ODINP_ROJECT\orbit-app-\installer\Output\ORBIT-Setup-1.0.0.exe .\downloads\ -Force
```

## Deploy (GitHub + Vercel)

This folder is a self-contained git repo (`mloudifa/orbitweb`) and the
repo root is the site root — `index.html` sits at the top level.

```powershell
cd C:\Users\2_D\ODINP_ROJECT\weborbitsite
git push -u origin main
```

Then on [vercel.com](https://vercel.com): **Add New → Project → Import**
`mloudifa/orbitweb`. Keep the defaults:

- **Framework Preset:** Other
- **Build Command / Output Directory:** leave empty (static files, no build step)

Deploy, and Vercel serves the page plus the installer at
`/downloads/ORBIT-Setup-1.0.0.exe` — which is exactly what the download
buttons link to. Every push to `main` redeploys automatically.

> Note: the ~61 MB installer is committed to this repo on purpose so the
> download works straight from the Vercel deployment (under GitHub's
> 100 MB per-file limit). If downloads ever outgrow Vercel's bandwidth,
> move the installer to a GitHub Release and point the two buttons at it.
