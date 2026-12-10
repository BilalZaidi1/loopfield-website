# The app's theme, copied for the brand test

The site mirrors the app's look. The app lives in the `loopfield` repository, so `src/theme/brand.test.ts` checks
the site against these copies of its theme files instead of the files themselves:

| Copy | From the `loopfield` repository |
| --- | --- |
| `tokens.ts.txt` | `apps/mobile/src/theme/tokens.ts` |
| `motion.ts.txt` | `apps/mobile/src/theme/motion.ts` |
| `Brand.tsx.txt` | `apps/mobile/src/components/Brand.tsx` |

Copied on 10 Dec 2026 from `enhancements` at `8db36b4`; the files last changed there on 11 Nov 2026 (`7dcab99`).
They end in `.txt` so the site's type check and lint leave them alone.

When the app's colours, springs or mark change, copy the three files here again and run `npm test`. Anything that
fails is what the site must follow, in `src/theme/brand.ts` and `src/app/globals.css`.

Nobody has to remember: every Monday `.github/workflows/brand-drift.yml` compares these copies with the app's files on
`enhancements` and opens an issue labelled `brand-drift` when they differ, then closes it once the copy matches again.
A pull request that changes this folder fails the same check until the copy matches. Run it any time from the
repository's Actions tab ("Brand drift", Run workflow). If the app's work moves to `main`, change `APP_REF` in the
workflow; if `loopfield` becomes private, add a read-only token for it as the repository secret `APP_REPO_TOKEN`.
