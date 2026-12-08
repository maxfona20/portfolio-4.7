# Max Fona Portfolio

Computer Science, cybersecurity, and web development portfolio with two project case studies.

Live site: https://portfolio-lab-fona.netlify.app/

## Run locally

Run `python3 -m http.server 8000` and open http://localhost:8000. No installation or build step is needed.

## Project files

- `index.html`: home, about, project search, and contact.
- `secure-document-service.html` and `manoo.html`: case studies.
- `thank-you.html`: contact form confirmation.
- `styles.css`, `theme.js`, and `interactions.js`: responsive styling, saved dark/light mode, and search.
- `assets/`: the two case-study diagrams and favicon used by the site.
- `vendor/`: Fuse.js 7.1.0 and its required license.
- `netlify.toml`: deployment settings and response headers.

## Deployment

Netlify publishes the repository root from `main`, with no build command. Contact submissions require Netlify Forms detection to be enabled.

## Credits

[OpenAI Codex](https://openai.com/codex/) and [ChatGPT](https://chatgpt.com/) assisted with code, copy editing, original SVG diagrams, documentation, and validation. Case studies use existing portfolio notes; conceptual diagrams and planned improvements are labeled. AI did not conduct interviews or verify private project code.

The two diagrams and favicon were created for this portfolio with AI assistance. No third-party photography is displayed. Search uses [Fuse.js 7.1.0](https://github.com/krisk/Fuse/tree/v7.1.0), distributed under Apache 2.0; its license is retained in `vendor/FUSE-LICENSE.txt`.
