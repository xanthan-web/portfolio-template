---
title: AI Context for This Site
layout: base
---

# AI Context: Xanthan Portfolio Template

Paste this file into an AI assistant (Claude, ChatGPT, etc.) before asking for help with this site. It gives the AI the context it needs to make accurate, working edits.

---

## What This Is

This is a Jekyll static site built on the **Xanthan** framework, hosted on GitHub Pages. It uses Liquid for templating and its own CSS, with custom properties for all visual styling. There is no Bootstrap or other CSS framework, no build tools, and no JavaScript framework.

---

## File Map

| File / Folder | Purpose |
|---|---|
| `_config.yml` | Site title, author, description, search, analytics |
| `index.md` | Homepage — text intro + auto-generated card stack |
| `research.md`, `teaching.md`, `creative.md`, `cv.md` | Content pages |
| `_data/nav-top.yml` | Top navigation links (YAML list) |
| `_data/nav-profile.yml` | Profile photo, name, role, bio, social links |
| `assets/css/base.css` | Xanthan's default CSS variables — read it, don't edit it |
| `assets/css/themes/` | Theme files — the owner's colors and fonts go in one of their own here |
| `_includes/` | Reusable components (figure, jumbotron, etc.) |
| `_layouts/` | Page templates (`base`, `nav-profile`) |
| `docs/` | Full Xanthan documentation |

**Do not edit** files in `_layouts/`, `_includes/`, or `assets/js/` unless the user specifically asks to change framework behavior.

---

## Front Matter

Every `.md` page opens with a YAML block between `---` lines. Required fields:

```yaml
---
title: Page Title
layout: base          # or nav-profile (adds the left profile sidebar)
---
```

Fields that control the homepage card stack:

```yaml
homepage: true        # include this page as a card on the homepage
position: 2           # card order (lower = earlier)
summary: One or two sentences shown on the card.
thumbnail: assets/images/your-image.jpg
thumbnail-position: center   # CSS background-position (optional)
thumbnail-zoom: 1.2          # CSS background-size multiplier (optional)
```

---

## Navigation

`_data/nav-top.yml` — top navbar:

```yaml
- title: "Research"
  url: /research
- title: "Writing"
  url: /writing
```

`_data/nav-profile.yml` — the profile block at the top of the homepage, drawn by `{% raw %}{% include layout/profile-intro.html %}{% endraw %}`. The `nav-profile` sidebar layout reads the same file:

```yaml
image_url: /assets/images/profile/photo.jpg
name: Your Name
role: Associate Professor of History    # optional; the sidebar ignores it
description: One or two sentence bio.
links:
  - title: GitHub
    url: https://github.com/yourhandle
    icon: fab fa-github
```

Icon values use Font Awesome 5 class names (`fas fa-envelope`, `fab fa-twitter`, etc.).

---

## CSS Design System

All colors, fonts, and spacing are controlled by CSS custom properties. The defaults are in `assets/css/base.css`. **Put changes in the owner's own theme file, not in `base.css`:** a file such as `assets/css/themes/my-theme.css`, switched on with `theme_css: my-theme` in `_config.yml`. Make one if there isn't one. If `theme_css` already names a theme that came with Xanthan, copy that file under a new name and change the copy. **Never hardcode hex values in page content** — set the variables instead.

Key variables (in `:root`):

```css
/* Backgrounds */
--bg-page: var(--warm-white);
--bg-card: var(--warm-light);
--bg-nav: var(--sage-deep);

/* Text */
--text-body: var(--sage-dark);
--text-h1: var(--golden-clay);
--text-h2: var(--sage);

/* Accents */
--accent-primary: var(--sage);
--accent-border: var(--golden-clay);

/* Fonts */
--font-heading: 'Space Grotesk', 'Inter', sans-serif;
--font-body: 'Source Sans 3', sans-serif;
--font-serif: 'Lora', serif;
```

Named palette colors (defined above the semantic variables):

```css
--sage: #6b8e7f;
--sage-dark: #2d3e35;
--golden-clay: #b8956a;
--warm-white: #f5f3f0;
--warm-light: #e8e4df;
--amber: #f59e0b;
```

To change the site's color scheme, set the semantic variables to new values in the theme file's `:root` — or define new palette color names there and point the semantic variables at them. Do not redefine Xanthan's own palette names.

**Pre-built themes** in `assets/css/themes/` (e.g. `dark-energy.css`, `terra-cotta.css`) show the complete override pattern.

---

## Components (Liquid Includes)

Used inside `.md` files with `{% raw %}{% include ... %}{% endraw %}` syntax. Parameters are named with hyphens.
Review the _includes folder and see the references at https://xanthan-web.github.io/docs/reference/component-library for details.
---

## Layouts

- `layout: base` — full-width page, top navbar only. Every page in this template uses it, including the homepage.
- `layout: nav-profile` — adds a left profile sidebar driven by `_data/nav-profile.yml`. Available, but not used here: the homepage shows the same profile as a full-width block instead, via `{% raw %}{% include layout/profile-intro.html %}{% endraw %}`

---

## Image Paths

Images live in `assets/images/`. Reference them with a path relative to the site root:

```
assets/images/photo.jpg          ✓ correct
/assets/images/photo.jpg         ✓ also works
../assets/images/photo.jpg       ✗ don't use relative paths
```

---

## Adding and Removing Pages

**Add a page:**
1. Create `pagename.md` in the root folder with front matter (`title`, `layout`).
2. Add an entry to `_data/nav-top.yml`.
3. Add `homepage: true` + `summary` + `thumbnail` + `position` to make it appear on the homepage card stack.

**Remove a page:**
1. Delete the `.md` file.
2. Remove its entry from `_data/nav-top.yml`.

---

## ScrollStories

Scroll-driven narrative pages with parallax background images are available via the `scrollstory` layout and `_includes/scrollybox/` components. See `scrollstories/` for examples and `docs/scrollstories/` for documentation. This is an advanced feature — point the user to the docs rather than generating scrollstory code from scratch.
