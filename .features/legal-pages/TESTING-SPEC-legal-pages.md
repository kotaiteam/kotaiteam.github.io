# TESTING SPEC: Legal Pages — Privacy Policy and Terms of Service

## Build

- [ ] `rake test` (or `bin/bridgetown build`) completes without errors.
- [ ] `output/privacy/index.html` and `output/terms/index.html` exist.

## Pages

- [ ] `/privacy/` and `/terms/` load (and `/privacy` and `/terms` redirect to them on GitHub Pages).
- [ ] The page hero shows "Privacy Policy" / "Terms of Service". The browser tab title is "<Title> | KOTAI".
- [ ] Headings, lists, bold text and links render with Bulma `.content` styling.
- [ ] The content column is no wider than 48rem on desktop and has side padding on mobile (375px), with no horizontal scroll.
- [ ] Links work: OAIC, `mailto:info@kotai.team`, `tel:+61415772685`, and the cross-links from Terms to `/privacy/`.
- [ ] Entity details are correct on both pages: Kotai Pty Ltd, ABN 45 693 109 769, Surry Hills NSW 2010 address.

## Footer

- [ ] On every page type (home, services, about, contact, case studies, 404), the footer's "Privacy Policy" and "Terms of Service" links go to `/privacy/` and `/terms/`.

## Regression

- [ ] Other pages using `layout: page` (e.g. `/posts/`) are unchanged: the 48rem width rule applies only to `data-page="privacy"` and `data-page="terms"`.
