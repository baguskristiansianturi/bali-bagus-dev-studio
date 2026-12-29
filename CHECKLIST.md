# Project Quality Checklist

This checklist is the working quality gate for Bali Bagus Dev Studio. Update it whenever implementation, decisions, testing, or deployment status changes.

## Visual system
- [x] Keep the monochrome black / white / soft-grey visual direction with restrained emerald accents.
- [x] Use one shared content-width and gutter system.
- [x] Establish a consistent homepage H1 / H2 / H3 scale and readable body-copy rhythm.
- [x] Reorganize the shared footer into clear brand, navigation, and support groups.
- [ ] Audit every page for heading hierarchy, paragraph readability, card spacing, and consistent section rhythm.
- [ ] Remove any remaining arbitrary font-size and spacing inconsistencies across inner pages.
- [ ] Evaluate Poppins as the proposed primary typeface before changing the current Inter default.
- [ ] Provide five selectable font-family options in the studio's typography system.

## Responsive and accessibility
- [x] Keep responsive CSS and reduced-motion behavior in the existing lightweight architecture.
- [ ] Verify 320, 360, 390, 768, 1024, and 1440 CSS-pixel widths in a real browser.
- [ ] Check horizontal overflow, text wrapping, tap targets, keyboard focus, and contrast at each breakpoint.
- [ ] Review all icons and replace non-SVG icon dependencies with reusable SVG icons.
- [ ] Build and maintain an industry-oriented reusable SVG icon library.

## Content and information architecture
- [x] Add a homepage section explaining tangible project deliverables.
- [ ] Review all public copy for clarity, completeness, consistency, and accurate scope.
- [ ] Ensure each page has one clear H1 and logical H2/H3 nesting.
- [ ] Confirm all footer and primary navigation destinations resolve correctly.

## Technical quality
- [x] Preserve the existing vanilla HTML/CSS/JavaScript architecture.
- [x] Validate shared footer JavaScript syntax after the visual refinement.
- [ ] Add automated HTML, CSS, link, and accessibility checks.
- [ ] Add browser-based regression tests before broad component changes.

## Deployment gate
- [ ] Confirm the latest GitHub Pages deployment completes successfully.
- [ ] Open and inspect the published website after deployment.
- [ ] Record the deployed URL, commit SHA, and visual QA result here.

## Latest checkpoint — 2026-12-29
- [x] Homepage content and typography refinement committed to `main`.
- [x] Shared footer redesigned and generic social placeholders removed.
- [x] README and master project document updated.
- [x] JavaScript syntax check passed.
- [x] Homepage has one H1, four deliverable cards, and no unresolved local links.
- [x] CSS brace balance verified.
- [x] Shared footer has three navigation groups and no obsolete credit line.
- [ ] Published deployment and rendered-browser checks remain unverified (no push workflow run was returned; live Pages could not be reached from this environment).
