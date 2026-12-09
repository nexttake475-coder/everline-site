# Phase 2B — Canonical Website Navigation & Product Discovery (review candidate)

## Scope
This branch proposes `/docs` as the single public website source. It does **not** alter GitHub Pages settings or deploy or merge any code.

## Changed files
- `docs/index.html`: retain existing homepage message and design direction; add accessible global navigation and tool-discovery CTA.
- `docs/assets/styles.css`: shared responsive black/matte-gold styles.
- `docs/about.html`, `docs/tools.html`, `docs/contact.html`: new informational site pages.

## Preservation
- Existing `docs/product-pages/**` and `docs/landing-pages/**` bytes remain unchanged.
- Caption Generator canonical price **$5**; no checkout changes or new commercial authority.
- PWLC canonical price **$19**; no inferred or invented PWLC checkout URL.
- The Power Words expanded pack remains **coming soon** with its checkout disabled; it is **not** PWLC.
- Existing product checkout links, protected destinations, source custody, AD-01, release HOLDs, P4 Pending, no-paid-spend, and publication approvals remain unchanged.
- `site/` left untouched; do not delete or redirect it before deployment-source validation.
- Contact page does not invent a support email, form backend, or available consulting offer.

## Review gates (NOT YET ACCEPTED)
1. Verify exact `main` baseline and changed-file scope.
2. Validate all internal relative URLs from the proposed GitHub Pages root.
3. Verify mobile 390px and desktop navigation visually; keyboard focus and contrast.
4. Compare protected product and landing-page blob SHAs to `main`.
5. Confirm the real GitHub Pages source and domain before any merge; `/docs` is a proposal, not a verified deployment configuration.
6. Confirm commercial language, prices, protected destinations and all HOLDs.
7. Independent review of diff; no automatic merge, deployment or release readiness declaration.

**Disposition: review candidate only — operational HOLD preserved.**
