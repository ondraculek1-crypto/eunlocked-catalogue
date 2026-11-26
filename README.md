# EUnlocked cloud catalogue — ready to activate, not deployed

This folder is a standalone GitHub repository package. It includes only the read-only source updater, tests and public job catalogue. It contains no user profiles, application notes, browser storage, photos or website frontend. Copy its contents (including `.github`) to the root of the selected repository.

The GitHub Actions workflow runs at 01:17, 07:17, 13:17 and 19:17 UTC (02:17/08:17/14:17/20:17 in Czech winter time; one hour later in summer). It also supports manual Run workflow. It tests adapters, refreshes official sources, then commits only `data/catalogue.json`. No website is deployed. No paid AI, API keys or npm dependencies are required.

## Activation

1. Select a GitHub repository and upload these files to its default branch. Nothing has been uploaded or enabled by preparing this package.
2. Enable GitHub Actions if necessary and run “Refresh official EUnlocked catalogue” once. The workflow needs write access to its catalogue branch. Repository rules may require a dedicated allowed branch or a change in workflow permissions.
3. Connect local EUnlocked using `EUNLOCKED_CLOUD_REPOSITORY=owner/repository` and optional `EUNLOCKED_CLOUD_BRANCH=main`. For a private repo, provide `EUNLOCKED_GITHUB_TOKEN` on the local server only, with read access to that repo’s contents. Never commit or put a token in app.js.
4. Start EUnlocked. It downloads the latest catalogue at startup, checks for new cloud data while running, and keeps the local copy during outages. A refresh in the UI downloads the latest cloud result; it does not trigger a GitHub workflow.

Public-repository standard hosted runners are free under GitHub’s current policy. Private repositories use the account’s included Actions quota and can incur charges if billing permits overage; keep paid usage disabled or spending limits at zero. This low-frequency workflow is small, but no universal private-account free allowance is assumed.

Scheduled workflows are best-effort: they can be delayed, run only on the default branch, and public-repository schedules can be disabled after 60 days without repository activity. Check GitHub’s current rules and the Actions run status. No exact-time or forever-free availability guarantee is implied.

Official docs:
- https://docs.github.com/en/actions/concepts/billing-and-usage
- https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows

## Local verification

`npm test` needs Node.js 20+ and no installation. `npm run update` requires internet access and updates only the public catalogue. Data validation, timeouts, allowlisted official hosts, failure preservation and expiry behavior are the same as the local app.
