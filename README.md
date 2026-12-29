# SCP: Secret Facility Website

The landing page for **SCP: Secret Facility**, a first-person SCP horror game in development with Godot.

Live site (GitHub Pages): <https://icychippyfishy.github.io/SCP-Secret-Facility/>

Plain HTML, CSS and JavaScript: no frameworks, no build step, no dependencies. Everything is published straight from the `main` branch.

## Structure

```
index.html          All page content (text, links, sections) and inline SVG logo/icons
404.html            Custom "lost in the facility" page for GitHub Pages
css/style.css       All styling; colors, fonts and spacing are CSS variables at the top
js/main.js          Mobile menu, scroll reveal, FAQ accordion, scroll spy, card glow
assets/logo.svg     Project logo (vector source)
assets/logo.png     Project logo (raster copy, used for social preview images)
assets/favicon.svg  Favicon (project logo on a dark tile)
robots.txt          Allows search engines to index the site
```

## Preview locally

Open `index.html` directly in a browser, or serve the folder:

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

## Editing the content

- **Text, roles, FAQ, links**: edit `index.html`. Sections are labelled with HTML comments (`<!-- ============ ROLES ============ -->`).
- **Colors / theme**: edit the `:root` variables at the top of `css/style.css` (`--accent` is the signal-orange accent).
- **Role descriptions**: in the `#roles` section of `index.html`. The current blurbs are flavour copy; rewrite them freely.
- **Logo**: the inline symbols `#sf-logo` and `#sf-logo-mono` live at the top of `index.html` (and `#sf-logo` in `404.html`); `assets/logo.svg` is the standalone vector. If the logo changes, update those together with `assets/favicon.svg` and `assets/logo.png`.
- **Links to update later**
  - itch.io / GameJolt release links: footer "Project" column (`soon` entries) + FAQ answers.
  - Early Godot builds: add download buttons in the hero and/or Development section once they exist.
- **Google Fonts**: loaded from Google Fonts in `<head>`; system fallbacks are already defined if the request fails.

## Publishing

GitHub Pages is configured to deploy from `main` → `/` (root). Pushing to `main` updates the live site automatically, usually within a minute.

`404.html` uses absolute paths (`/SCP-Secret-Facility/...`) so it works from the project Pages URL. If the site ever moves to a custom domain or a user page, update those paths (or delete `404.html`).

## Credits & licenses

- Uses assets from **SCP: Containment Breach** and **SCP: Secret Laboratory** under their Creative Commons licenses; all credit belongs to the original creators.
- The original **Minecraft modpack** is on [Planet Minecraft](https://www.planetminecraft.com/project/scp-secret-facility/).
- Fan-made project: not affiliated with or endorsed by the SCP Foundation wiki, Undertow Games, Northwood Studios, or Mojang Studios.
