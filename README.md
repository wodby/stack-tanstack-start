# TanStack Start application stack for Kubernetes on Wodby

Deploy TanStack Start applications on Kubernetes with Wodby.

This repository defines the Wodby stack manifests and default service
composition for TanStack Start.

<!-- wodby:generated:start -->

## Stack contract

- [TanStack Start stack on Wodby](https://wodby.com/stacks/tanstack-start)
- [Browse Wodby application stacks](https://wodby.com/stacks)
- [TanStack Start stack guide](https://wodby.com/docs/2.0/stacks/catalog/tanstack-start/)
- [Wodby stack documentation](https://wodby.com/docs/2.0/stacks/)
- [Stack manifest reference](https://wodby.com/docs/2.0/stacks/template/)

## Start from a boilerplate

Use one of the compatible boilerplates exposed by this stack's services to
start with Wodby CI build configuration:

- [TanStack Start Boilerplate](https://github.com/wodby/tanstack-start-boilerplate)

## Service definitions

- [Node.js (TanStack Start) service](https://github.com/wodby/service-tanstack-start)
- [PostgreSQL service](https://github.com/wodby/service-postgres)
- [Valkey service](https://github.com/wodby/service-valkey)
- [Mailpit service](https://github.com/wodby/service-mailpit)
- [OpenSMTPD service](https://github.com/wodby/service-opensmtpd)
- [Gotenberg service](https://github.com/wodby/service-gotenberg)
- [OpenTelemetry Collector service](https://github.com/wodby/service-opentelemetry-collector)

## What's included

| Component / service | Default configuration |
| --- | --- |
| Node.js<br>`tanstack-start` | required; enabled by default; links: `db` → `postgres`, `redis` → `valkey`, `sendmail` → `mailpit`, `otel` → `otel-collector` |
| PostgreSQL<br>`postgres` | optional; disabled by default; volumes: `data` 10 GB |
| Valkey<br>`valkey` | optional; disabled by default |
| Mailpit<br>`mailpit` | optional; disabled by default |
| OpenSMTPD<br>`opensmtpd` | optional; disabled by default |
| Gotenberg<br>`gotenberg` | optional; disabled by default |
| OpenTelemetry Collector<br>`otel-collector` | optional; disabled by default |

Enabled optional services are selected by default but can be excluded when an
app is created. Disabled optional services are available but not selected by
default. Required services cannot be excluded.

## Validate the stack manifest

```bash
wodby stack validate-manifest stack.yml --org <org-id>
```

<!-- wodby:generated:end -->

## Deploy this stack

Start from [TanStack Start Boilerplate](https://github.com/wodby/tanstack-start-boilerplate), or connect your own compatible
source repository.

Review service versions, storage, links, and optional components when creating
the application. The same stack can be reused across development, staging, and
production environments.

## Maintain a custom version

1. Fork this repository.
2. Edit the stack manifest.
3. Import the repository as a [Git-backed stack](https://wodby.com/docs/2.0/stacks/create/#create-a-git-backed-stack).

When replacing or renaming a stack service, update every related link target
and derivative reference. Stack-local names and referenced service names are
distinct identifiers.
