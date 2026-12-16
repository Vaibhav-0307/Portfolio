# Vaibhav Bhagat — Portfolio

Personal portfolio website of **Vaibhav Bhagat**, a 3rd-year Computer Science Engineering student at Ballarpur Institute of Technology (BIT Ballarpur).

**Live site:** https://vaibhav-0307.github.io/Portfolio/

Built with plain HTML, CSS and JavaScript. There is no framework, no build step and no dependencies to install: the whole site is one file, `index.html`.

---

## Features

- **Scroll-driven color transitions.** The page background and card colors change smoothly as you move between sections.
- **VB logo.** The V stays black and the B stays white in every section. The tab icon (favicon) uses the same mark.
- **Interactive hero name.** "Vaibhav Bhagat" is drawn on a canvas (a vanilla JavaScript version of the React Bits *TechText* effect). Hovering a letter shows a dashed outline and selection frame, letters can be dragged and spring back, and clicking a letter makes it bounce. When nobody is hovering, the effect sweeps across the text by itself.
- **Full-screen menu with a proximity effect.** The burger menu uses a vanilla version of the React Bits *LineSidebar* effect. Items shift, change color and extend a marker line as the cursor gets close, and the section you are in is highlighted.
- **Crosshair cursor.** On desktop, thin lines follow the mouse with X/Y tags, snap brackets around links and buttons, and ring-pulse on click (a vanilla version of the React Bits *Crosshair*). It switches itself off on touch devices.
- **Projects loaded from GitHub.** The Projects section lists public repositories from the `Vaibhav-0307` GitHub account, so new work appears without editing the page.
- **Skill cards** grouped as Frontend, Programming & Databases, and Tools & Deployment.
- **Contact helpers.** Email link, one-tap *Copy Email* button and a GitHub link.
- **Responsive.** Designed mobile first and checked down to 360px wide, with no sideways scrolling.
- **Respects reduced motion.** Visitors who turn on "reduce motion" get a calmer page.
- **Link previews and SEO basics.** Title, description, canonical URL, Open Graph and Twitter tags, and structured data (JSON-LD).

## Sections

| # | Section | What it shows |
|---|---------|---------------|
| – | Home | Name, subtitle and main buttons |
| 01 | About | Short introduction, focus and availability |
| 02 | Skills | Three skill cards |
| 03 | Projects | Selected projects loaded from GitHub |
| 04 | Experience | Learning beyond the classroom |
| 05 | Achievements | Milestones along the way |
| 06 | Education | B.Tech in Computer Science Engineering, BIT Ballarpur |
| 07 | Contact | Email, copy email and GitHub |

## Tech stack

- HTML5, CSS3, vanilla JavaScript (ES6+)
- Google Fonts: **Figtree** (body) and **Sora** (hero and About name)
- HTML Canvas for the hero text and the crosshair
- GitHub REST API (public repositories endpoint) for the Projects section
- Hosted on GitHub Pages

## Project structure

```
.
├── index.html     # the entire site: markup, styles and scripts
├── og-image.jpg   # image used for link previews (add this file to the repo root)
└── README.md
```

## Run it locally

1. Download or clone the repository.
2. Open `index.html` in a browser.

For the most accurate behavior, serve it over HTTP instead of opening the file directly, for example:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000. The GitHub projects list needs an internet connection.

## Customize

Everything is in `index.html`. Search for these to find what you need:

| What to change | Where to look |
|----------------|---------------|
| Text, skills, education, experience | The matching `<section id="...">` in the HTML |
| Section colors | `data-bg` (page), `data-card` (cards) and `data-logo-color` on each `<section>` |
| Contact email | Search for `bhagatvaibhav610@gmail.com` (link, copy button and structured data) |
| GitHub username for Projects | The `GH` value in the projects script |
| Hero name effect | The `TechText(el, { ... })` call near the bottom. Options such as `labels`, `specks` and `sweep` can be set to `false` or `0` to calm it down |
| Crosshair look | The settings object at the start of the Crosshair script (`color`, `opacity`, `lineStyle`, `showCoordinates`) |
| Menu effect strength | The `.line-sidebar` variables in the CSS (`--max-shift`, `--marker-length`) |

If you add a new section, give it an `id`, the `data-bg`, `data-card` and `data-logo-color` attributes, and add it to both the left-hand list and the burger menu.

## Deploy to GitHub Pages

1. Put `index.html` (and `og-image.jpg`) at the root of the repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and the `/ (root)` folder, and save.
4. After a minute or two the site is live at `https://<username>.github.io/<repository>/`.

If the repository name or username changes, update the canonical, Open Graph and Twitter URLs in the `<head>` and the structured data to match.

## Accessibility and performance notes

- Real links and buttons are used for navigation, so the site works with the keyboard and screen readers. The hero name falls back to plain text if the canvas script cannot run.
- Animations pause when the hero is off screen, and the crosshair only runs for mouse and trackpad users.
- The page loads only two Google Fonts and has no external JavaScript libraries.

## Credits

- The hero text, menu and crosshair effects are rewritten in vanilla JavaScript from components by [React Bits](https://reactbits.dev). Check their license terms before reusing that code elsewhere.
- Fonts: Figtree and Sora from Google Fonts.

## Contact

- Email: bhagatvaibhav610@gmail.com
- GitHub: [@Vaibhav-0307](https://github.com/Vaibhav-0307)

© 2026 Vaibhav Bhagat
