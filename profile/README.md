<p align="center">
  <a href="https://pixsame.com">
    <img src="https://raw.githubusercontent.com/pixsame/pixsame/main/assets/pixsame/pixsame-lockup-adaptive.svg" alt="pixsame logo" height="84">
  </a>
</p>

<h3 align="center">pixsame. to the pixel.</h3>

<p align="center">Open-source visual regression testing. Catch the pixels that changed, say what changed in words, and approve the ones that should have.</p>

<p align="center">
  <a href="https://pixsame.com">Website</a> ·
  <a href="https://pixsame.com/docs/getting-started/install">Docs</a> ·
  <a href="https://github.com/pixsame/pixsame/discussions">Discussions</a> ·
  <a href="https://visual-regression.dev/manifest">Run manifest</a>
</p>

*Pix* as in pixel, *same* as in identical. One run manifest is shared by every runner, so the same review tools work whichever test framework you use.

## Packages

| | |
| --- | --- |
| [**`@pixsame/cypress-plugin-visual-regression-diff`**](https://www.npmjs.com/package/@pixsame/cypress-plugin-visual-regression-diff) | Visual regression for Cypress, with a review screen in the runner. Formerly `@frsource/cypress-plugin-visual-regression-diff`. |
| [**`@pixsame/playwright-visual-regression-diff`**](https://www.npmjs.com/package/@pixsame/playwright-visual-regression-diff) | The same flow for Playwright, with an optional remote browser in Docker. |
| [**`@pixsame/vitest-visual-regression-diff`**](https://www.npmjs.com/package/@pixsame/vitest-visual-regression-diff) | The same flow for Vitest browser mode. |
| [**`pixsame`**](https://www.npmjs.com/package/pixsame) | Command line: review failed comparisons, refresh old baselines, check what an edit changed. |
| [**`@pixsame/analysis`**](https://www.npmjs.com/package/@pixsame/analysis) | Says what changed in a failed comparison, in plain words. No model, no network. |

## Products

| | |
| --- | --- |
| [**pixsame for GitHub**](https://github.com/pixsame/github-app) | A GitHub App that turns the run manifest into a check run and a pull request comment with old, diff and new thumbnails, and an **Approve** button. Free to use, free to self-host. |
| [**Run manifest**](https://visual-regression.dev/manifest) | The runner-agnostic JSON format every pixsame tool reads and writes: JSON Schema, types, reader, writer, merger. |

## Where to start

- New to pixsame? Read the [docs](https://pixsame.com/docs/getting-started/install) and pick the package for your test runner.
- Coming from `@frsource`? See [Migrating from @frsource](https://pixsame.com/docs/getting-started/migrate-from-frsource).
- Something is broken or missing? Open an [issue](https://github.com/pixsame/pixsame/issues) or start a [discussion](https://github.com/pixsame/pixsame/discussions).

The packages and the GitHub App are MIT. To support the work, use [GitHub Sponsors](https://github.com/sponsors/FRSOURCE), [Patreon](https://www.patreon.com/frsource) or [Buy Me a Coffee](https://www.buymeacoffee.com/FRSOURCE).
