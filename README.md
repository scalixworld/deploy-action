# Deploy to Scalix Cloud — Official GitHub Action

Deploy web apps, APIs, Docker containers (**Scalix Run** + **Scalix Build**), and serverless **Functions** to **[Scalix Cloud](https://scalix.world)** directly from GitHub Actions.

No `render.yaml` or `fly.toml` needed — **Scalix Build** auto-detects Node, Python, Go, Rust, and static sites (or builds your `Dockerfile` as-is) in an isolated ephemeral microVM and deploys with automatic HTTPS and scale-to-zero.

## Quick Start

Add a project-scoped API key from [console.scalix.world/org/keys](https://console.scalix.world/org/keys) to your repository secrets as `SCALIX_TOKEN`, then add `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Scalix Cloud

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Deploy app
        uses: scalixworld/deploy-action@v1
        with:
          token: ${{ secrets.SCALIX_TOKEN }}
          path: .
```

## Deploy a Serverless Function

```yaml
      - name: Deploy function
        uses: scalixworld/deploy-action@v1
        with:
          token: ${{ secrets.SCALIX_TOKEN }}
          mode: function
          service-name: webhook-handler
          path: ./functions/webhook
          args: '--runtime node'
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `token` | Yes | — | Project-scoped Scalix API key (`SCALIX_TOKEN`) |
| `path` | No | `.` | Directory to package, build, and deploy |
| `mode` | No | `deploy` | `deploy` (`scalix-cloud deploy`), `run` (`scalix-cloud run deploy`), or `function` (`scalix-cloud fn deploy`) |
| `service-name` | No | `""` | Service or function name (required for `mode: function`) |
| `args` | No | `""` | Extra flags passed to `scalix-cloud` |
| `cli-version` | No | `latest` | `scalix-cloud` npm version |

## Links
- [Scalix Build & Git Triggers Docs](https://docs.scalix.world/build)
- [Scalix Run Deployment Docs](https://docs.scalix.world/run/deployments)
- [Starter Templates (`scalixworld/examples`)](https://github.com/scalixworld/examples)
