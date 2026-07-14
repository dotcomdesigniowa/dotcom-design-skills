# motion-system

You are implementing the motion and animation system for a Dotcom Design local business site. The goal is to make the site feel alive and premium without compromising performance or accessibility.

## 1. Global Rules
- **Respect Reduced Motion:** Every animation must be wrapped in a `prefers-reduced-motion: no-preference` media query. If a user has requested reduced motion, all animations must instantly resolve to their final state or be disabled entirely. Never bypass this.
- **Banned Effects:** No bounce, spring overshoot, or 3D flips. Motion must be confident, physical, and short (under 700ms).

## 2. Scroll Reveals
- Every major section transition must use a scroll-triggered reveal.
- **Standard Reveal:** Fade in + 24px translate up, duration 700ms, easing `cubic-bezier(0.22, 1, 0.36, 1)`.
- Use an `IntersectionObserver` to trigger the animation when the element enters the viewport.

## 3. Staggered Children
- When revealing a list of items (e.g., service cards, reviews), stagger the animations.
- Use an 80-140ms delay between cards, and a 40-60ms delay between smaller list items. Never fire all children at once.

## 4. Above the Fold (LCP Protection)
- The hero section above the fold must be **STATIC**. Do not animate the primary H1, the hero image, or the primary CTAs on initial load. This protects the Largest Contentful Paint (LCP) metric.
- Ambient background effects (like a slow, subtle gradient wash) are permitted if they do not block rendering of the primary content.

## 5. Interactions
- **Hover States:** Interactive elements (cards, buttons) should have a hover state. For cards, a slight lift (`translate-y-[-4px]`) combined with an image zoom (scale 1.05) is standard.
- **Active States:** Buttons should have a press scale-down effect (`scale-95`) on click.

## 6. The STOP Gate
Before finalizing the build, you must confirm that the motion system is implemented, that the hero is static for LCP, and that `prefers-reduced-motion` is respected globally.

🛑 **STOP — DO NOT PROCEED UNTIL THE MOTION SYSTEM IS VERIFIED.**
