# DevPulse

DevPulse is a Laravel and React application for team standups, schedules, workspaces, and integration-driven delivery.

## Stack

- PHP 8.3 or 8.4
- Laravel
- Inertia
- React
- TypeScript
- Tailwind CSS

## Development

Install dependencies and run the normal Laravel/Vite workflow for this app.

Set `DEMO_USER_PASSWORD` in your local `.env` before running `php artisan db:seed`.
There is no default demo password: seeding stops before creating data if it is unset.
The local login shortcuts use the same value. Recent users and the demo password
are only included in login responses when `APP_ENV=local`; never use that
setting on a public deployment. Changing this variable does not change passwords
of existing accounts; reset those separately if they used a previous demo password.

## GitHub Actions runners

Tests and lint use the `CI_TEST_RUNNER` repository variable. Deployment uses
`CI_DEPLOY_RUNNER`. Each defaults to `ubuntu-latest` when unset. There are
currently no release jobs; future release jobs should use `CI_RELEASE_RUNNER`
with the same fallback. Test and release providers can be configured independently.

To configure them, install the desired provider's GitHub app and grant this
repository access. For [Sengi](https://sengi.run/docs), also connect the
repository to a Sengi project; the Basic choice uses
`sengi-basic-2-ubuntu-2404`. [Avrea](https://docs.avrea.com/getting-started/)
uses `avrea-ubuntu-latest`. Check provider availability, credits, and runner
compatibility before switching; an unavailable label can leave jobs queued.
There is no automatic failover. GitHub Hosted uses `ubuntu-latest`.

Create a fine-grained personal access token with access to this repository and
**Variables: read and write**, and save it as the repository Actions secret
`CI_CONFIG_TOKEN`. Once the configuration workflow is present on the default
branch, open Actions → **Configure CI runners** → **Run workflow** and choose
both providers. The manually dispatched workflow runs on GitHub Hosted, updates
only `CI_TEST_RUNNER` and `CI_RELEASE_RUNNER`, and does not deploy. If the token
is missing or lacks access, the run fails; if the second update fails, the first
may already have been applied. Rerun after correcting the problem. The token must
remain valid and authorized; rotate or revoke it as appropriate. Deployment has
its own independent variable and is not changed by this workflow.
