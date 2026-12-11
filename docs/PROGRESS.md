# Progress log

Working file kept current so work survives context limits. Newest first.

The site was built in the app's repository, `BilalZaidi1/loopfield`, as `apps/web` from 19 Nov to 10 Dec 2026, and moved
here with its history on 10 Dec. The two oldest entries below were copied on 11 Dec from that repository's
`docs/PROGRESS.md`. Their paths (such as `apps/web` and `apps/mobile`), branches and pull request numbers belong to that
repository.

## 10 and 11 Dec 2026: the site has its own repository

* The site moved here from `apps/web` in `BilalZaidi1/loopfield`, with its history (the 76 commits that touched it), so
  the app's code and the website's code can't affect each other. One commit made it stand alone: its own lockfile at the
  versions production used, CI, and a copy of the app's theme files in `brand-source/` for the brand test.
* Vercel `loopfield-web` builds from this repository's `main`; www.loopfield.live has been served from here since
  `5b6a535`.
* A weekly check (`.github/workflows/brand-drift.yml`, PR #1) compares `brand-source/` with the app's theme on the app
  repository's `main` (PR #2) and opens a `brand-drift` issue when the copy falls behind.

## 10 Dec 2026: the marketing site's pull requests come together

* PR #24 (the product story, the light and dark sections and their layout fixes, `llms.txt`) and PR #21 (the site builds without files outside `apps/web`) are merged into `feat/marketing-site`, the branch of PR #4. `enhancements` at `8db36b4` is merged in too, so PR #4 merges without conflicts.
* The website is the one in production: www.loopfield.live serves `daa041b`, the head of PR #24, and `apps/web` here is identical to it apart from PR #21's README note. Outside the site, `enhancements` wins: the app's first tour slide keeps "Run a loop, claim the ground" (the site branch had left a capital C there from a reverted edit).
* The line "Seasons start empty. The all-time map remembers." went with PR #24, which reworded the groups section, so nothing on the site names the all-time map and there is nothing to rename to Conquest.
* Lockfile: npm's own merge of the conflicted lockfile dropped the optional builds for other platforms (Mac, Windows, ARM) and most integrity hashes, so each entry was rebuilt from the side it came from. It keeps every entry of `enhancements`, the site's packages are at the versions in production, and a clean `npm ci` verified every hash. The one version change for the app: `@posthog/core` 1.63.1 → 1.69.1 and `@posthog/types` 1.419.0 → 1.425.1, which the site's PostHog needs and the app's SDK allows (as when PR #4 was opened).
* Checks: `npm run verify` passes every step this machine can run: typecheck, rules engine, the app's lint and 334 jest tests, the site's typecheck, lint, 106 tests and production build, and the secret scan. The three database steps need PostGIS, which this machine lacks; nothing under `supabase/` changed, and CI runs them.

## 19 Nov 2026 (later): marketing site

* New workspace `apps/web` (`@loopfield/web`, Next.js 16.4 App Router). Branch `feat/marketing-site` from `enhancements`. Plan: the claude.ai project doc `marketing-site-plan.md`.
* One scroll-driven page in the app's dark theme. A 3D hex city (three.js, React Three Fiber 9, WebGL 2) plays the story beside the copy: the hero loop closes, how it works, a practice board where the visitor draws a loop, rivals, route titles, clubs, progress badges, privacy, a phone tour and the final call. Store buttons go through `/get`; the waitlist uses Resend double opt-in.
* Pages the stores require: `/privacy` and `/terms` (pilot drafts), `/support`, `/delete-account` and `/press`. Also Open Graph image, sitemap, robots and 404.
* Defaults until the owner decides: both stores in waitlist state; Loopfield's own pills until the official badges are added; publisher "Loopfield"; placeholder support email; 18+; no "free forever" promise.
* Checks: typecheck, lint, vitest 92 (brand drift against `apps/mobile`), production build. Headless Chrome screenshots at desktop and phone sizes with WebGL, reduced motion, and a scroll-through video. First-load JS is about 173 KB gzipped (Next and React about 130 KB of it); the 3D bundle is about 292 KB gzipped.
* The install moved the shared `@posthog/core` from 1.63.1 to 1.69.1 and `@posthog/types` from 1.419.0 to 1.425.1. `posthog-react-native` in the app uses them too, within its declared ranges; the app's typecheck and jest (161 in 21 suites) still pass.
* Opened as a pull request into `enhancements`; no Vercel project or deployment yet.
