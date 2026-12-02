# Maximilian Jatzkowski — portfolio

Static portfolio for IT security and SOC work. No framework, no build step, no
tracking. Open `index.html` and it works.

**Live:** <https://noxwer-beep.github.io/portfolio/>  
**Repo:** <https://github.com/Noxwer-beep/portfolio>

## Pages

| File | Content |
| --- | --- |
| `index.html` | Home: current focus, selected work, background, contact |
| `security.html` | Security work: Vantage, Bastet, homelab SOC, Metasploitable 2, Splunk trainer |
| `cv.html` | Public CV in German, without phone number or photo |
| `vantage.html` | Case study: authorised network scanner |
| `warden.html` | Case study: homelab health and drift |
| `homelab.html` | Case study: Proxmox, OPNsense, VLANs and the SOC on top |
| `404.html` | Static not-found page |

The site is English. The CV is German because it is written for the German job
market.

## Structure

    portfolio/
    ├── index.html
    ├── security.html
    ├── cv.html
    ├── vantage.html
    ├── warden.html
    ├── homelab.html
    ├── 404.html
    ├── css/
    │   ├── styles.css       tokens, layout, components
    │   ├── project.css      case-study prose
    │   ├── cv.css           screen and print CV
    │   └── fonts.css        self-hosted font faces
    ├── js/
    │   ├── head.js          adds .js before first paint
    │   ├── main.js          clock, theme, scroll reveal
    │   └── 404.js
    ├── assets/
    │   ├── cv.pdf           generated from cv.html
    │   ├── og.png           1200×630 link preview
    │   └── …                screenshots and logo files
    ├── sitemap.xml
    └── robots.txt

## Preview locally

    python -m http.server 8787
    # http://localhost:8787

Opening the files directly with `file://` also works. Nothing is fetched at
runtime except the self-hosted fonts.

## CV PDF

`assets/cv.pdf` is generated from `cv.html` with headless Edge:

    & 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe' `
      --headless --disable-gpu --no-pdf-header-footer `
      --print-to-pdf='assets/cv.pdf' `
      'file:///C:/path/to/portfolio/cv.html'

Check that it stays two pages after content changes. The public CV intentionally
has no phone number, street address or photo.

## Design notes

- Two themes, dark first; the choice is stored in `localStorage`.
- Self-hosted Space Grotesk, Instrument Serif and JetBrains Mono. No Google Fonts
  request.
- Scroll reveals are progressive enhancement. Without JavaScript, all sections
  are visible.
- `prefers-reduced-motion` disables animation and smooth scrolling.
- Keyboard focus uses a visible outline; the theme toggle and nav are reachable
  by tab.
- Layout studies in the Designs section link to the separate `showcase` repo and
  are secondary to the security work.

## Deployment

GitHub Pages serves the repository root. A second copy runs on the homelab behind
a rootless-Podman nginx container; operational notes live there, not in this
repository.

## License

MIT for the code. The writing, screenshots and design are mine — read them, learn
from them, don't republish them as your own.
