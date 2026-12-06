## 1. Helper

- [ ] 1.1 Add `src/util/motion.ts` exporting `prefersReducedMotion()` (one commit, `feat`)

## 2. JS gaps (one commit per file)

- [ ] 2.1 `usePageTransition`: navigate immediately and stay `idle` under reduced motion
- [ ] 2.2 `useFadeIn`: skip the `gsap.from` tween under reduced motion
- [ ] 2.3 `useTypewriter`: set full text, mark complete, fire `onComplete`, skip tween; confirm
      ScrollRevealText and Hero callers still behave
- [ ] 2.4 `Hero`: `motion-reduce:transition-none` on wordmark and scroll-cue line; instant
      `scrollIntoView` under reduced motion
- [ ] 2.5 `LandmarkScene`: `motion-reduce:transition-none` on caption block and scroll-cue line
- [ ] 2.6 `pages/portfolio/whitehawk/index.tsx`: instant `scrollIntoView` under reduced motion

## 3. CSS gaps (one commit per file)

- [ ] 3.1 `scroll-reveal.css`: add `.reveal--persist` to the reduce block
- [ ] 3.2 `index.css`: top-level reduce block disabling `.animate-fade-in` and
      `.animate-fade-in-persist`; disable `underline-build` width transition

## 4. Consolidate existing checks (one commit per file, `feat`: switches to a new method)

- [ ] 4.1 `Flipbook`: use `prefersReducedMotion()`
- [ ] 4.2 `PortfolioParallax`: use `prefersReducedMotion()`
- [ ] 4.3 `TransitionOverlay`: use `prefersReducedMotion()`

## 5. Verify

- [ ] 5.1 `pnpm run format` and `pnpm run lint --fix` scoped to changed files
- [ ] 5.2 `pnpm run build` passes
- [ ] 5.3 DevTools reduced-motion emulation: walk `/`, `/about`, `/portfolio`,
      `/portfolio/whitehawk`, `/contact`; confirm no movement, instant navigation, full text
- [ ] 5.4 Same walk with emulation off: animations unchanged
- [ ] 5.5 Update `.claude/CLAUDE.md` reduced-motion note to point at `util/motion.ts`
