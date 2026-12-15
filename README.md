<div align="center">

# Infrastructure

Local development environment

[![CI](https://github.com/dz-market/infra/actions/workflows/ci.yml/badge.svg)](https://github.com/dz-market/infra/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/dz-market/infra)](https://github.com/dz-market/infra/releases)
[![License](https://img.shields.io/github/license/dz-market/infra)](LICENSE)

</div>

## Getting started

Requires Docker Compose and Task.

```bash
cp .env.example .env
```

### Run everything

```bash
task up
```

The HTTP API is available through Envoy at `http://127.0.0.1:8080`.

```bash
curl -i http://127.0.0.1:8080/healthz
```

### Local development

Use `--deps` to start dependencies and migrations without the selected applications.
Use `--exclude` to skip individual applications when starting the environment.

```bash
task up -- --deps auth user
task up -- --exclude auth
task up -- --exclude auth --exclude user
```

When running application locally, use `host.docker.internal` to make them accessible from containers.

```bash
AUTH_SERVICE_ADDR=host.docker.internal:50051 \
task up -- --exclude auth
```

### Manage

```bash
task ps             # Container status
task logs -- vault  # Follow service logs
task stop           # Stop containers
task down           # Remove containers, keep data
task nuke           # Remove containers and all data
```