# compose-file-doctor

A zero-dependency CLI that audits Docker Compose files for safer local and production defaults: exposed ports, privileged containers, latest images, secrets, healthchecks, volumes, and restart policy.

```bash
npx compose-file-doctor docker-compose.yml --profile strict
npx compose-file-doctor compose.yml --format markdown
```

## Why people use it

`docker compose up` is often the first thing users run in an open-source project. A risky compose file can expose ports publicly, run privileged containers, leak secrets through environment variables, mount the host filesystem, or rely on `latest` images. This tool gives maintainers a fast checklist before shipping compose templates.

## Checks

- Services have `image` or `build`.
- Images avoid `latest`.
- Strict mode recommends image digest pinning.
- Containers do not run privileged.
- Containers avoid root user where possible.
- Host networking and host PID namespace are flagged.
- Long-running services define `healthcheck`.
- Long-running services define `restart` policy.
- Public port bindings are flagged.
- SSH port exposure is rejected.
- Secret-like `environment` values are rejected.
- Secret-like config without Compose `secrets` is flagged.
- Host root mounts are rejected.
- `docker.sock` mounts are rejected.
- Explicit read-write mounts are flagged in strict mode.
- Strict mode recommends explicit networks.

## CLI

```text
compose-file-doctor <compose.yml> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx compose-file-doctor docker-compose.yml --profile strict --fail-on-warning
```

## Good fit for

- open-source app starters
- self-hosted templates
- local development stacks
- Dockerized SaaS demos
- pull request checks for compose changes
