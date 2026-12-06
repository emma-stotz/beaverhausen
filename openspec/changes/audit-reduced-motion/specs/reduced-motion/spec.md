## ADDED Requirements

### Requirement: Page transitions navigate immediately under reduced motion
When `prefers-reduced-motion: reduce` matches, `transitionTo(path)` SHALL navigate without the
flood/hold/drain delay and SHALL leave the transition state `idle`.

#### Scenario: Internal link click with reduced motion
- **WHEN** reduced motion is on and the user activates a `TransitionLink` to another route
- **THEN** the route changes in the same tick, with no overlay and no ~1.7s wait

#### Scenario: Internal link click without reduced motion
- **WHEN** reduced motion is off
- **THEN** the flood, hold, drain sequence runs unchanged

### Requirement: GSAP animations are instant under reduced motion
Every GSAP tween or timeline SHALL either be skipped or run with zero duration and no translate
when reduced motion is on.

#### Scenario: Fade-in on scroll
- **WHEN** reduced motion is on and a `FadeIn` element enters the viewport
- **THEN** the element is fully visible at its final position with no translate or fade

#### Scenario: Typewriter
- **WHEN** reduced motion is on and a typewriter line mounts
- **THEN** the full text renders immediately and `onComplete` fires

### Requirement: CSS animations and transitions that move content are disabled
Every CSS `animation` and every Tailwind/CSS `transition` that animates transform, translate,
size, or position SHALL be disabled under reduced motion. Opacity-only transitions MAY remain.

#### Scenario: Scroll-driven keyframe class
- **WHEN** reduced motion is on and an element uses `.reveal--persist`, `.animate-fade-in` or
  `.animate-fade-in-persist`
- **THEN** no animation runs and the element renders in its visible end state

#### Scenario: Transform transition
- **WHEN** reduced motion is on and the Hero wordmark or a LandmarkScene caption toggles state
- **THEN** it snaps to the new state without animating transform or height

#### Scenario: Underline hover
- **WHEN** reduced motion is on and the user hovers an `underline-build` element
- **THEN** the underline appears at full width without a width transition

### Requirement: Programmatic scrolls jump under reduced motion
Programmatic scrolls SHALL use instant behavior when reduced motion is on.

#### Scenario: Scroll cue click
- **WHEN** reduced motion is on and the user activates the Hero or WhiteHawk scroll cue
- **THEN** the page jumps to the target without smooth scrolling
