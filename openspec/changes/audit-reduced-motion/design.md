## Context

Reduced-motion handling exists in three styles today: inline `window.matchMedia(...)` in JS
(Flipbook, PortfolioParallax, TransitionOverlay), `@media (prefers-reduced-motion: reduce)` blocks
in colocated CSS, and Tailwind `motion-reduce:` variants on SVG landmarks. The audit in
`proposal.md` lists the gaps. This design picks one mechanism per layer.

## Goals / Non-Goals

**Goals:**
- Close every gap in the proposal with the smallest diff per file.
- One JS helper so new GSAP code has an obvious thing to call.

**Non-Goals:**
- Live re-render when the OS setting flips mid-session.
- Removing opacity-only fades.
- A user-facing motion toggle.

## Decisions

**1. JS: one helper, read at call time.**

```ts
// src/util/motion.ts
export const prefersReducedMotion = () =>
  window.matchMedia('(prefers-reduced-motion: reduce)').matches
```

Read inside the GSAP callback / click handler, not at module load, so it is current at the moment
of animating. Alternatives: `gsap.matchMedia()` (auto-reverts on change, but heavier per call site
and overkill for one-shot tweens); a `useReducedMotion` hook with state + listener (adds a
subscription for a value read once per animation). Existing inline checks migrate to the helper,
one commit per file.

**2. usePageTransition: early return.**

```ts
if (prefersReducedMotion()) { void navigate(path); return }
```

State stays `idle`, so `TransitionOverlay` never mounts. No timeline needed.

**3. useFadeIn: skip the tween.** `gsap.from` with nothing to tween leaves the element in its
natural state. Simplest correct result.

**4. useTypewriter: set full text and complete.** Inside `useGSAP`, before tweening:
`setDisplayed(text); setIsComplete(true); onCompleteRef.current?.(); return`. Callers that chain
on `onComplete` (ScrollRevealText, Hero) keep working.

**5. Tailwind transitions: `motion-reduce:transition-none`.** Applied only where a transform,
height or translate is animated (Hero wordmark, Hero scroll cue, LandmarkScene caption and cue).
Matches the existing landmark convention.

**6. Smooth scrolls:** `behavior: prefersReducedMotion() ? 'instant' : 'smooth'`. Two call
sites; not worth a wrapper.

**7. CSS gaps:** add `.reveal--persist` to the existing reduce block in `scroll-reveal.css`; add a
top-level reduce block in `index.css` for `.animate-fade-in*` (top level, not `@layer`, for the
polyfill). Add `transition: none` for `underline-build` pseudo-elements inside its existing rule
via a nested `@media`.

## Risks / Trade-offs

- [Helper read once per call, not subscribed] → acceptable; the next animation picks up the new
  value.
- [`animation: none` on scroll-driven fade leaves element at opacity 1] → that is the desired end
  state; verify no class relies on `forwards` to hide content.
- [Typewriter `onComplete` now fires synchronously in the effect] → check callers do not assume a
  delay (e.g. setState loops).

## Migration Plan

Ship per file. Rollback is a revert of individual commits. Verify with DevTools > Rendering >
Emulate `prefers-reduced-motion: reduce` on `/`, `/about`, `/portfolio`, `/portfolio/whitehawk`,
`/contact`.

## Open Questions

None.
