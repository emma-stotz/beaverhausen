## Why

The site is animation-forward, and `prefers-reduced-motion` support is inconsistent. Flipbook,
PortfolioParallax, TransitionOverlay, the landmark SVGs and most scroll-driven CSS respect it.
Several GSAP hooks, Tailwind transitions, smooth scrolls and two CSS classes do not. One gap is a
functional bug: reduced-motion users wait ~1.7s on every navigation while an invisible overlay
"plays".

## What Changes

Audit result. Already compliant (no change):

- `Flipbook`, `PortfolioParallax`, `TransitionOverlay` (JS `matchMedia` checks)
- `static-about.css`, `contact.css`, `parallax-landscape.css`, `portfolio-parallax.css`
- Landmark SVG cattails / lily pads (`motion-reduce:animate-none`)
- `ChapterArtifactToggle` (`motion-reduce:transition-none`)

Gaps to fix:

- `usePageTransition`: skip flood/hold/drain timeline and navigate immediately under reduced
  motion (overlay already returns `null`, so the delay is dead time).
- `useFadeIn`: drop the `y: 16` translate and duration under reduced motion.
- `useTypewriter`: show full text immediately under reduced motion.
- `Hero`: wordmark `transition-[opacity,transform]` and scroll-cue `transition-[height]`.
- `LandmarkScene`: `transition-all` with `translate-y-2`, scroll-cue `transition-[height]`.
- `scrollIntoView({ behavior: 'smooth' })` in `Hero` and `pages/portfolio/whitehawk`.
- `scroll-reveal.css`: `.reveal--persist` missing from the reduce block.
- `index.css`: `.animate-fade-in` / `.animate-fade-in-persist` have no reduce block.
- `underline-build`: hover width transition.

Before / after (intent):

```ts
// before: useFadeIn
gsap.from(ref.current, { opacity: 0, y: 16, duration: 0.8, ... })

// after
if (prefersReducedMotion()) return
gsap.from(ref.current, { opacity: 0, y: 16, duration: 0.8, ... })
```

```tsx
// before
className="transition-all duration-700 ... translate-y-2"
// after
className="transition-all duration-700 motion-reduce:transition-none ... translate-y-2"
```

## Non-goals

- Removing opacity-only fades (About, sun, portfolio hero). Fades are not vestibular motion and
  are allowed under WCAG 2.3.3.
- An in-site motion toggle. OS setting only.
- Fixing `animate-blink` in `Typewriter` (class is undefined, so nothing animates today).
- Reacting live to the OS setting changing mid-session beyond what each read already gives.

## Capabilities

### New Capabilities

- `reduced-motion`: every animation, transition and programmatic scroll on the site honors
  `prefers-reduced-motion: reduce`.

### Modified Capabilities

None.

## Impact

- `src/hooks/usePageTransition.ts`, `useFadeIn.ts`, `useTypewriter.ts`
- `src/components/landing/Hero.tsx`, `src/components/portfolio/LandmarkScene.tsx`
- `src/pages/portfolio/whitehawk/index.tsx`
- `src/components/landing/scroll-reveal.css`, `src/index.css`
- New one-line helper `src/util/motion.ts`; existing inline checks in Flipbook,
  PortfolioParallax, TransitionOverlay may migrate to it.
- No new dependencies.
