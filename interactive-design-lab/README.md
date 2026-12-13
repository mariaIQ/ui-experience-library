# Interactive Design Lab — v0.1

An original implementation inspired by the before/after website comparison shown in a Stivens.io social post on 13 December 2026. The original website and upstream source/licence could not be verified. No original site code, imagery, branding or assets were copied; this is not a fork or a full site clone.

## Run
Open `index.html` locally, or from the repository root run:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000/interactive-design-lab/ . No dependencies or build steps.

## Included
| Pattern | Implementation |
|---|---|
| Before/after | CSS clipping, native range, pointer drag, reset |
| Hover lift | CSS transition with keyboard focus equivalent |
| Spotlight | Decorative pointer tracking, reduced-motion handling |
| Action feedback | Button pulse and live status |
| Disclosure | Native button, aria-expanded and hidden state |

## AI coding prompt
Reimplement the chosen pattern using the target project's semantic tokens. Preserve keyboard controls, native semantics, touch behavior, status announcements, reduced motion and responsive layouts. Add automated tests and verify the result with keyboard, screen reader and touch before release. Do not import unlicensed assets.

## Verification checklist (not yet executed)
- Compare at 0%, 50%, 100%; drag in both directions; reset; use arrow and Home/End keys.
- Confirm mobile scrolling, pointer cancellation, zoom and narrow layouts.
- Check focus visibility, contrast, status announcement, reduced motion and disclosure state.
- Test in current Chromium, Firefox and Safari; run accessibility and performance checks.

No production-readiness or WCAG conformance claim is made. Reference: https://stivens.io/ (source unavailable at time of implementation).
