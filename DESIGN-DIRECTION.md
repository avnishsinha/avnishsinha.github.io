# Miranda-inspired broadsheet — design decision record

## Goal
An editorial portfolio for software engineering recruiters and collaborators. Style inspired by Refero's public *Miranda design system* (https://styles.refero.design/style/3f6e3076-e77f-487e-b212-3b5946a34e87), not a reproduction of the Miranda website.

## Research / reference lock
- **Primary:** Miranda: warm parchment stock, black ink, condensed high-impact serif typography, newspaper layout, print-like dividers, dense three-column editorial work gallery, sparse ember-orange punctuation.
- **Identity constraint:** retain the original physics-driven hanging badge, real research/project proof, original photography, and portfolio-specific project narratives.
- **Role rules:** parchment for base canvas; ink for copy/banners; muted charcoal for metadata; ember-orange restricted to small punctuation and focus affordances. No gradients/glass/blur; editorial images square-cornered.
- **Type:** Georgia/Times fallback instead of proprietary Canopee and Editorial New; use larger compressed tracking on display headlines and readable serif body copy.
- **Media:** keep existing Cal Hacks photography. Project illustrations are schematic illustrations, not claimed screenshots. Replace with actual project imagery when available.

## Decision ledger
| Decision | Source / rule | Why |
| --- | --- | --- |
| Cream page and ink typography | Miranda visual style | Distinctive, printable broadsheet identity |
| Black full-width section banners | Miranda display-block motif | Strong navigation through long engineering resume |
| Three-column desktop projects | Miranda project grid | Editorial browseability without overwhelming detail |
| Orange restricted to small details | Miranda single accent discipline | Avoid competing with project content |
| Interactive hanging band survives | Existing portfolio / user requirement | Preserve memorable engineering interaction |
| Reduced motion static badge | Existing implementation / accessibility | Prevent forced animated experience |
| Work, CV, research and direct contact remain | December 2026 CV / portfolio goals | Recruiter usability and factual evidence |

## Review checklist
- Run `npm ci && npm run build` on this branch.
- Compare at widths 360, 390, 768, 1024, 1440 px. Check display headings never clip.
- Test interactive badge with mouse and touch; ensure texture stays readable and drag releases on pointer cancel.
- Check all expanded engineering details, repository links, CV print view and keyboard navigation.
- Check Lighthouse and `npm audit`; the badge's heavy graphics payload and audit warnings were previously noted and are not resolved here.
- Obtain visual approval before merging. The branch is not a production deployment.
