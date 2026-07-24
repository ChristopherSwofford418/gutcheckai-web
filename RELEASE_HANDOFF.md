# GutCheck AI Web Redesign — Deployment Handoff

> **Status:** The public-web redesign is complete and locally validated. No production deployment has been made from this working tree.

## Scope delivered

| Area | Delivered change |
|---|---|
| Homepage | Responsive, privacy-forward public launch page aligned to the redesigned mobile product and focused on the daily observation journey. |
| Positioning | Replaced diagnostic-style and unsupported claims with wellness-oriented, supportable language. |
| Conversion | Clear, honest App Store call to action leading to the live GutCheck AI listing. |
| Privacy | Rewritten policy covering account data, private photos, optional AI consent, privacy-minimized product analytics, account deletion, and storage posture. |
| Terms | Rewritten terms aligning subscription, optional AI use, wellness-only limitations, and deletion terms with the iOS product. |
| Search | Updated canonical sitemap and robots configuration for `https://gutcheckai.io`. |
| Browser hardening | Added focused static-site security and permissions headers through `vercel.json`. |

## Validation completed

| Check | Result |
|---|---|
| Desktop homepage preview | Loaded successfully in a local static preview. |
| Mid-page layout and navigation | Confirmed during browser review. |
| `/privacy` and `/terms` routes | Resolved and rendered successfully in the static preview. |
| HTML validation | Passed after semantic and void-element corrections. |
| Patch integrity | `git diff --check` passed. |
| Stale-domain / claims scan | Completed; the public App Store call to action and live domain references were verified. |

## Production deployment checklist

1. In Vercel, confirm **gutcheckai.io** and the preferred canonical hostname point to this repository/project.
2. Deploy the feature branch to a preview URL first and repeat desktop and mobile-width checks.
3. Verify the App Store button opens the live listing for **GutCheck AI: Know Your Gut** (`6777498249`).
4. Confirm the public Privacy Policy and Terms routes have the final support contact and current effective date required by the business.
5. Confirm `sitemap.xml`, `robots.txt`, and the configured primary domain all use `https://gutcheckai.io`.
6. Review headers in the Vercel response, especially the content-security and permissions policy values, and expand only when a deliberate site feature requires it.
7. Deploy to production only after the matching iOS 1.4.0 privacy and subscription behavior has passed TestFlight validation.

## Claims guardrail

The website must remain a public product-marketing surface, not a second unauthenticated health-data app. Do not add user health logging, photo uploads, AI chat, or subscription checkout to this static site until the product has a separately designed, authenticated web experience with parity in consent, private storage, entitlement verification, and account deletion.
