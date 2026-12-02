# GitHub traffic history

The [traffic history workflow](../.github/workflows/traffic-history.yml) uses [github-repo-stats](https://github.com/jgehrcke/github-repo-stats) to save daily GitHub traffic snapshots on the `github-repo-stats` branch. It collects at 23:23 UTC and publishes the latest [dashboard](https://ale-benassi.github.io/fontzie/) and [PDF report](https://ale-benassi.github.io/fontzie/report.pdf) to GitHub Pages.

## Set up or renew access

1. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new) limited to `ale-benassi/fontzie`. Give it **Administration: Read** to fetch traffic and **Contents: Read and write** to save history. Set an expiration and renew the token before it expires.
2. Save it as `GHRS_GITHUB_API_TOKEN` in the repository’s [Actions secrets](https://github.com/ale-benassi/fontzie/settings/secrets/actions).
3. Set the source to **GitHub Actions** in the repository’s [Pages settings](https://github.com/ale-benassi/fontzie/settings/pages).
4. On `main`, run [Preserve GitHub traffic history](https://github.com/ale-benassi/fontzie/actions/workflows/traffic-history.yml). Confirm both jobs succeeded and open the dashboard and PDF.

Without the secret, the workflow reports that collection was skipped. If publishing fails after collection, the data remains on the `github-repo-stats` branch. Fix the issue and rerun the workflow to replace the previous dashboard. If the repository is renamed, move the saved statistics directory to match the new owner and repository name before the next collection.

The archived data and reports are public. The first run can recover only GitHub’s current 14-day traffic window. Daily unique visitor and cloner counts can include the same people across days. Clones can include automated activity and do not measure extension installs.
