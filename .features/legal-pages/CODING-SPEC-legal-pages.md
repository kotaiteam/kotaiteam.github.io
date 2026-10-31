# CODING SPEC: Legal Pages — Privacy Policy and Terms of Service

## Context

The footer links "Privacy Policy" and "Terms of Service" in `src/_components/footer.liquid` currently point to the home page (`/`). The webinar funnel (events.kotai.team), LinkedIn event registrations and the planned remarketing pixels (LinkedIn Insight Tag, Meta Pixel, Google tags) need a published Privacy Policy and Terms at stable URLs.

## Scope

- Privacy Policy and Terms of Service for **Kotai Pty Ltd (ABN 45 693 109 769)**, covering the website, landing pages, webinar funnel and LinkedIn event registration.
- Not client services: those are governed by each client's signed proposal or agreement, and the Terms say so.
- Explicitly covers: contacting people who register for Kotai events on LinkedIn, remarketing, and advertising pixels (including hashed-email audiences such as LinkedIn Matched Audiences and Meta Custom Audiences).
- Governing law: New South Wales. Mediation and arbitration in Sydney (Resolution Institute; *Commercial Arbitration Act 2010* (NSW)).
- Contact: info@kotai.team, +61 415 772 685, L1 457–459 Elizabeth St, Surry Hills NSW 2010.

## Implementation

| File | Change |
|---|---|
| `src/privacy.md` | New page. `layout: page`, `page_id: privacy`, `permalink: /privacy/`. Markdown content. |
| `src/terms.md` | New page. `layout: page`, `page_id: terms`, `permalink: /terms/`. Markdown content. |
| `src/_components/footer.liquid` | Footer links point to `/privacy/` and `/terms/` via `relative_url`. |
| `frontend/styles/kotai.css` | Limit the content column to `48rem` on the two legal pages (scoped by `body[data-page]`) for readable line length. |

The existing `page` layout renders the `page_hero` component with the page title, then the content inside Bulma's `.content` class, which styles headings, lists and links in Markdown. No new components or JavaScript are needed.

## Content maintenance

Each page has an *Effective date* line at the top. Update it whenever the text changes.
