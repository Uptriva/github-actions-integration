# Uptriva deploy notification for GitHub Actions

Report deployments from your GitHub Actions workflows to Uptriva. Each deploy
becomes an event on your status page timeline, can fire event rules (incidents,
alerts, webhooks) and feeds the deploy correlation in AI incident analysis:
when a monitor starts failing minutes after a rollout, the analysis already
knows.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Deploy
        run: ./deploy.sh

      - name: Report deployment to Uptriva
        if: always()
        uses: Uptriva/github-actions-integration@v1
        with:
          connection-token: ${{ secrets.UPTRIVA_CONNECTION_TOKEN }}
          environment: production
          status: ${{ job.status == 'success' && 'success' || 'failed' }}
```

## Setup

1. In the Uptriva Connection Hub, add a CI/CD pipeline connection. Uptriva
   issues a scoped token that starts with `conn_` and can do exactly one thing:
   report deployments. No account access, no read permissions, revocable per
   connection.
2. Store it as the `UPTRIVA_CONNECTION_TOKEN` secret in your repository or
   organization settings.

That is all. The first deploy after that shows up in your event log.

## What gets reported

The action collects the workflow context GitHub already knows and sends it
along with the deploy: commit sha, branch, repository, run URL, workflow, job,
run number and the actor who triggered it. No manual bookkeeping, no extra
metadata files in your repo.

```json
{
  "provider": "github-actions",
  "environment": "production",
  "version": "1f2a3b4...",
  "pipeline_url": "https://github.com/you/repo/actions/runs/123456",
  "branch": "main",
  "actor": "dodoairliness"
}
```

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `connection-token` | required | The `conn_` token, usually `${{ secrets.UPTRIVA_CONNECTION_TOKEN }}` |
| `environment` | `production` | Environment name such as production or staging |
| `version` | workflow sha | Version or commit being deployed |
| `status` | `success` | `started`, `success` or `failed` |
| `event-name` | `deploy` | Event name; event rules match on it |
| `title` | generated | Event title override |
| `url` | empty | URL of the deployed service |
| `monitor-id` | empty | Attach the event to a monitor |
| `api-url` | `https://api.uptriva.com` | API base URL |
| `fail-on-error` | `false` | Fail the step when the notification cannot be delivered |

## Reporting failed deploys

A deploy that never rolled out is invisible to infrastructure monitoring, yet
it is exactly the one you want next to the incident. Because the step above
runs with `if: always()` and passes `${{ job.status }}`, a failed rollout
reports `failed` instead of disappearing: the timeline shows the attempt, and
rules can treat failed deploys differently from successful ones.

GitHub resolves `job.status` to `failure` rather than `failed`, which is why
the example maps the value instead of passing it through.

## Any other CI

The endpoint is not specific to GitHub. One POST with the same token reports a
deploy from any pipeline:

```sh
curl -X POST https://api.uptriva.com/api/v1/uptime/ingest/deploy \
  -H "Authorization: Bearer $UPTRIVA_CONNECTION_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"environment":"production","sha":"<commit-sha>","status":"success"}'
```

## License

MIT
