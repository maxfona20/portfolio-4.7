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

## Submission recheck — December 4, 2026

Reviewed the published site at source commit a0122fe against the final-project rubric.

- Fresh PageSpeed homepage audit: 100 Performance, 100 Accessibility, 100 Best Practices, and 100 SEO on both mobile and desktop. Report: https://pagespeed.web.dev/analysis/https-portfolio-lab-fona-netlify-app/7dvjv6au98dneh7f9nprah?form_factor=mobile . Screenshots: evidence/final/dec4-home-mobile-audit.jpg and dec4-home-desktop-audit.jpg. Earlier case-study audits above remain dated December 2.
- All five current published HTML pages pass W3C Nu validation with zero errors and zero warnings. Raw responses: validation/dec4-*.json.
- All source internal links and fragment targets resolve. Published home, both case studies, credits, and confirmation routes return HTTP 200. Published CSS matches the committed source.
- Native keyboard skip-link activation moves focus to main-content. Search for React finds one project; Clear restores both projects. Theme changes preserve the query and persist after reload. Both JavaScript files pass syntax checking.
- Four mobile-first CSS breakpoints remain present. The December 2 responsive evidence is retained. This review's viewport override did not change the reported browser width, so no new narrow-viewport test is claimed; the current desktop view was checked at 1280 pixels.
- Both detailed case studies retain process sections and original conceptual figures. Figures load successfully. Copy was reviewed; no spelling or grammar issue was identified. Project accuracy and personal qualifications remain the author's responsibility.
- Attribution remains public through the footer credits link and AI-USE.md. Third-party library licensing is retained. README is concise and contains setup and deployment instructions.
- Anti-slop review: no gradients, decorative shadows, animated ornaments, pill tags, or rounded card borders. Square controls, open project layouts, restrained shared colors, and project-specific descriptions give the site a consistent direction. This is design evidence, not a guarantee of an instructor's subjective assessment.
- Contact form markup is present, but server-side receipt and email delivery were not tested. The direct email link remains available.
- The repository is published to its existing custom Netlify subdomain. No unrelated project has been changed.

The stated build requirements are represented. Remaining external steps: author review of personal/project claims and timely D2L submission. Above-and-beyond grading cannot be guaranteed.
