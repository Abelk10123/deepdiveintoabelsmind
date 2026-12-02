# deepdiveintoabelsmind

Personal portfolio of Abel Kokkattu, a Computer Science student at the University of Nottingham looking for technology sales and consulting roles in London.

**Live site:** https://abelk10123.github.io/deepdiveintoabelsmind/

## Features

- Single-page profile: About me, Experience, Projects, Tech stack, Outside work, Travels and CV
- Light and dark themes that follow the system setting, with a manual toggle remembered in the browser
- CV preview on the page with a PDF download, and an internship certificate preview
- Travel gallery with captions, and alt text that still shows if an image fails to load
- A confirmation pop-up before leaving the site, opening the email app or downloading a file
- Responsive layout from 320px phones through tablets to desktop
- Accessibility basics: skip link, visible focus states, labelled icon buttons, alt text on every image, `prefers-reduced-motion` respected

## Tech stack

- HTML and CSS, inline in a single `index.html`
- A small amount of vanilla JavaScript for the theme toggle and the confirmation pop-up
- Google Fonts: Archivo and Source Serif 4
- Hosted on GitHub Pages

There is no framework, package manager or build step.

## Project structure

```
.
├── index.html     # The whole site: markup, styles and scripts
├── images/        # Portrait, travel photos, EV poster, certificate preview
├── cv/            # CV and internship certificate (PDF)
├── README.md
└── CHANGELOG.md
```

## Running locally

Clone the repository and serve the folder with any static file server, for example:

```bash
git clone https://github.com/Abelk10123/deepdiveintoabelsmind.git
cd deepdiveintoabelsmind
python -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly also works, but some browsers block local images and PDF previews from `file://` URLs.

## Deployment

GitHub Pages serves the `main` branch from the repository root. Every merge to `main` is deployed automatically, usually within a minute.

Changes go through a pull request. Releases are tagged on `main` using [semantic versioning](https://semver.org/) (`vMAJOR.MINOR.PATCH`) and recorded in [CHANGELOG.md](CHANGELOG.md).

## Content and privacy

- University coursework and team projects are listed without links, because their repositories are private. The code is available on request.
- Photos are resized to 1600px or less on the long side, with location and camera data removed.
- The published CV has personal contact details other than email removed.

## Contact

- Email: abelkokkattu@gmail.com
- LinkedIn: https://www.linkedin.com/in/abel-k-1192822a4/
- GitHub: https://github.com/Abelk10123

## Licence

All content, including text, photos, the CV and the certificate, is © Abel Kokkattu. All rights reserved.
