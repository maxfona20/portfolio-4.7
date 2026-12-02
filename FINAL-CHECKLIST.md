# Final portfolio verification

Scope: only https://github.com/maxfona20/portfolio-4.7 and its existing Netlify deployment.

## Accessibility and semantics

- Five pages pass the W3C Nu HTML Checker without errors or warnings. Raw results are in validation/final-*.json.
- Each page has a descriptive title, English document language, main landmark, primary navigation, skip link, and one primary heading.
- Figures have descriptive alternative text and captions. Diagrams are labeled as conceptual documentation.
- Form controls have explicit labels, native validation, autocomplete where appropriate, and required-field guidance.
- Native keyboard tests verified the skip link, section navigation, theme toggle, and search reset.
- Published PageSpeed results are recorded below, with report links and screenshots.

## Responsive design

- Mobile-first CSS uses four breakpoints: 480, 768, 1024, and 1280 CSS pixels.
- Browser checks at widths 360, 480, 768, 1024, and 1280 found no horizontal overflow on the homepage.
- Manoo case study and credits page were checked on a narrow viewport without horizontal overflow.
- A compact two-row header is used on phones. The case-study section navigation becomes a sticky sidebar only on large screens.

## Content

- Two detailed case studies: Secure Document Service and Manoo.
- Each includes context, problem, process, decisions, reflection or next steps, and an original labeled figure.
- Existing project descriptions are the factual source. In-progress work and recommended checks remain labeled.
- Removed the unverified 15-test claim from the final case-study narrative; no new outcomes or participant counts are claimed.
- Readable paragraphs, numbered process steps, concise lists, tags, and an in-page section index support scanning.

## Deployment and code

- Existing custom Netlify subdomain: https://portfolio-lab-fona.netlify.app/.
- README is replaced with concise current setup, file, and deployment information.
- Shared stylesheet and scripts support every portfolio page.
- No unrelated project is added or changed.
- Existing keyboard-operable dark/light toggle and Fuse.js search are retained.
- The homepage uses a system font and small original SVGs; it no longer requests a blocking remote web font or displays the large original photo.

## Professionalism and attribution

- A consistent cream/forest palette, typography, spacing, and navigation are shared across pages.
- Credits and AI use are disclosed at credits.html and AI-USE.md, linked from the footer.
- Diagrams are original AI-assisted vector illustrations; no stock photos or generated headshot are used.
- The original supplied photo is retained for history but not displayed.
- The third-party search library retains its license.
- No contact message was sent during testing. Server-side delivery requires Netlify Forms detection.

## Submission

The author still needs to submit the live URL and repository link in D2L before the course deadline. This workflow does not submit the assignment or verify the deadline.

## Published PageSpeed results

Checked December 2, 2026 after publishing commit 8099ed6. Lighthouse 13.6.0 reported 100 in every scored category for the homepage and both case studies, on mobile and desktop. Automated scores can vary and do not replace manual testing.

| Page | Profile | Performance | Accessibility | Best Practices | SEO | Report |
| --- | --- | --- | --- | --- | --- | --- |
| home | mobile | 100 | 100 | 100 | 100 | [PageSpeed](https://pagespeed.web.dev/analysis/https-portfolio-lab-fona-netlify-app/t21mq1h5uw2hw311fj94sm?form_factor=mobile) |
| secure-document-service | mobile | 100 | 100 | 100 | 100 | [PageSpeed](https://pagespeed.web.dev/analysis/https-portfolio-lab-fona-netlify-app-secure-document-service-html/0ma31a2hvddltk2xre5i4n?form_factor=mobile) |
| manoo | mobile | 100 | 100 | 100 | 100 | [PageSpeed](https://pagespeed.web.dev/analysis/https-portfolio-lab-fona-netlify-app-manoo-html/qm4yyuzhrhf9aw4pdyz5iy?form_factor=mobile) |
| home | desktop | 100 | 100 | 100 | 100 | [PageSpeed](https://pagespeed.web.dev/analysis/https-portfolio-lab-fona-netlify-app/t21mq1h5uw2hw311fj94sm?form_factor=desktop) |
| secure-document-service | desktop | 100 | 100 | 100 | 100 | [PageSpeed](https://pagespeed.web.dev/analysis/https-portfolio-lab-fona-netlify-app-secure-document-service-html/0ma31a2hvddltk2xre5i4n?form_factor=desktop) |
| manoo | desktop | 100 | 100 | 100 | 100 | [PageSpeed](https://pagespeed.web.dev/analysis/https-portfolio-lab-fona-netlify-app-manoo-html/qm4yyuzhrhf9aw4pdyz5iy?form_factor=desktop) |

Screenshots and the visible-score summary are saved in evidence/final/. All five published HTML responses also pass W3C validation without errors or warnings; see validation/published-*.json.

### Submission readiness

The technical, content, deployment, and attribution requirements have been addressed within this portfolio repository. Final grading of professionalism and above-and-beyond work belongs to the instructor. Timely submission still requires the author to submit the live URL and repository link through D2L.

## Border and shape refinement — December 2, 2026

- Removed rounded card outlines, pill-shaped technology tags, and rounded SVG panels.
- Project entries and search use open layouts and simple divider lines; controls use square corners.
- Input boundaries, keyboard focus outlines, and meaningful diagram boundaries remain visible.
- Earlier PageSpeed reports above document the preceding version; this visual refinement does not claim a fresh audit score.
