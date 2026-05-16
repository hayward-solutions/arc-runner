# arc-runner

Custom container image for the [GitHub Actions Runner Controller](https://github.com/actions/actions-runner-controller) scale sets.

The upstream `ghcr.io/actions/actions-runner` image is intentionally minimal — it ships just the runner agent, git, and a shell. It doesn't include Node.js, language runtimes, or cloud CLIs, so almost any non-trivial workflow fails with errors like `/usr/bin/env: 'node': No such file or directory` or `aws: command not found`. This repo layers the toolchain a typical workflow expects on top of the official base image, producing a drop-in replacement that behaves more like GitHub's hosted runners.

## What's included

On top of `ghcr.io/actions/actions-runner:2.334.0`:

| Tool                                                       | Why                                                                                                    |
|------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **Node.js 20 LTS**                                         | Required by every JavaScript-based action (`runs: using: node20` — almost all of them)                 |
| **AWS CLI v2**                                             | Cloud workflows, infrastructure scripts, LocalStack bootstraps                                         |
| **Docker CLI + Buildx + Compose**                          | Daemon lives in the dind sidecar; the client binaries need to be in the runner image to issue commands |
| **GitHub CLI (`gh`)**                                      | Inline `gh` calls — PR comments, release management, API queries                                       |
| **Python 3 + pip + venv**                                  | Many actions and helper scripts depend on it                                                           |
| `jq`, `unzip`, `zip`, `curl`, `git-lfs`, `build-essential` | Universal scaffolding                                                                                  |

The runner user is added to the docker group (GID 123) so it can talk to the dind sidecar's socket out of the box.

## Architectures

Built natively per architecture (no QEMU emulation):

- `linux/amd64` — built on `ubuntu-latest`
- `linux/arm64` — built on `ubuntu-24.04-arm`

The harptree cluster is arm64-only, but amd64 is built and published as well for portability and as a smoke test against the Dockerfile (the AWS CLI install URL is arch-pinned, for example — building both arches catches regressions).

## Image

`ghcr.io/hayward-solutions/arc-runner`

Tags published from `main`:

- `:latest` — moving tag, head of `main`
- `:sha-<short>` — immutable, one per commit. **Pin this in production.**

## Usage

```yaml
name: "runner"
image: "ghcr.io/hayward-solutions/arc-runner:sha-abcdef0"
```
