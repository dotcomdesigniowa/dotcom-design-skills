# audit-sequence

You are executing the mandatory 7-layer audit for a Dotcom Design build. This sequence must be run on Route #1 (the homepage) before any other routes are built, and again at the end of the project.

**Rule:** You must fix all issues in the current layer before moving to the next. If a fix in a later layer forces an HTML/CSS change, you must loop back to Layer 1.

## Layer 1: W3C HTML + CSS Validation
- Invalid HTML cascades into every other audit. Fix all structural errors first.
- **Action:** Validate the markup. (Note: use a cache-buster like `?v=2` on the validator URL if checking a live site).

## Layer 2: WAVE Accessibility
- Accessibility sits on top of valid structure.
- **Action:** Check contrast ratios, ensure all images have appropriate `alt` text (or `aria-hidden="true"` if decorative), verify heading order (no skipped levels), ensure form labels are programmatically associated with inputs (`htmlFor`), and check focus order.

## Layer 3: Mobile / Responsive UX
- **Action:** Check breakpoints at 320px, 768px, 1024px, and 1440px. Test navigation, tap targets, and ensure the mobile hamburger menu works correctly.

## Layer 4: Google PageSpeed Insights (PSI)
- **Action:** Check Core Web Vitals (LCP, INP, CLS) and overall scores. Ensure the hero video poster is preloaded to protect LCP. Fix render-blocking resources.

## Layer 5: GTmetrix
- **Action:** Perform waterfall analysis. Check file sizes, request counts, and caching headers.

## Layer 6: Cross-Browser
- **Action:** Verify rendering in Chrome, Safari, Firefox, and Edge.

## Layer 7: SEO Final Pass
- **Action:** Verify unique title tags, meta descriptions, H1s, canonical URLs, `robots.txt`, `sitemap.xml`, JSON-LD schema (e.g., `LocalBusiness`), and Open Graph tags.

## The STOP Gate
You must output a pass/fail report for each layer.

🛑 **STOP — DO NOT PROCEED UNTIL ALL 7 LAYERS PASS.**
