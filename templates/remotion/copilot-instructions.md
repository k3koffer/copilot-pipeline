# Remotion Project Conventions

## Stack

- Remotion (React + TS). Compositions + Zod schemas registered in `src/Root.tsx`.
- Assets (audio, images, fonts, clips) in `public/`, always via `staticFile()`.

## Roles

- **Architect:** Plan specs (w/h/fps/duration), `<Sequence>` timings, Zod props, `@remotion/*` deps. Skip deep animation docs.
- **Coder:** Load `remotion-markup` skill before editing scenes (+ `remotion-captions` for subtitles/lyrics).
- **Tester:** No unit tests for visuals. Validate via `npx tsc --noEmit` (or `npx remotion still <CompId>` on request). Visual QA is user's job in Studio.

## Guardrails (ZERO EXCEPTIONS)

- NEVER use CSS `transition`/`@keyframes`, `setTimeout`, `setInterval`, `requestAnimationFrame`.
- All motion MUST be deterministic: `useCurrentFrame()`, `useVideoConfig()`, `interpolate()`, `spring()`, `<Sequence>`.
- NEVER use `-webkit-text-stroke` (causes glyph overlap bugs in Chromium). Use multi-directional `textShadow` for outlines.
- Whenever adding/changing ANY field in a composition's Zod schema, ALWAYS populate it in `defaultProps` in `src/Root.tsx` in the same edit — missing keys crash Remotion Studio's `ZodObjectEditor` (`value is undefined`).

## Studio Interactivity

- Wrap top-level visual blocks (title, media player, popup card, lyrics container) in `<Interactive.Div name="...">` (or `<Interactive.Video>`) so they can be dragged/resized in Studio.
- NEVER wrap dynamic items inside `.map()` in `Interactive` — wrap their outer parent container instead.
- Separate positioning from animation: `<Interactive.Div>` handles outer layout/drag coordinates, while inner child elements handle frame-based motion (`spring`, `interpolate`).

## Verification Contract

- Test directory / pattern: `none`
- Test single: `none`
- Test filter: `none`
- Syntax / Typecheck: `npx tsc --noEmit`
- Lint / Format: `npx eslint <files>`
- Build / Smoke: `npx remotion still <composition-id> out/smoke.png --frame=<n>`
- Anti-cheat grep: `as any`, `@ts-ignore`, `@ts-expect-error`, `eslint-disable`, `Math.random(`
- Error log: `none`
