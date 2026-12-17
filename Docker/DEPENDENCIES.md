# Proposed dependencies and architecture decisions

**Status: proposal, not an approved stack or working deployment.** The repository
has no SDD, workflow diagram, SRS, application source, Dockerfiles, or package
manifests. The project handout lists example technologies, not team selections.
The architecture owner must confirm the stack and service boundaries in the SDD.

## Candidate local service topology

| Responsibility | Candidate image or dependency | Connection and data | Decision needed |
| --- | --- | --- | --- |
| Staff web interface | `nginx:stable-alpine` as a future static frontend server | Loopback port 8080; shares the `web` network with the API | Frontend framework, build output, routing, and whether NGINX is needed |
| Application API | `node:24-alpine` as a future backend runtime | Loopback port 3000; connects to `db` over the isolated `data` network; photo files in `photos` volume | Backend language/framework, API contract, authentication, photo handling, and runtime image |
| Assessment records | `postgres:17-alpine` | Internal port 5432 only; `postgres_data` named volume | Database choice, schema, migrations, backups, and retention |
| Photo storage | Docker named volume `photos` mounted into the API | File paths or keys referenced by assessment records | Whether files, object storage, or another service is appropriate; upload limits and backups |

These images are **candidates for discussion**, not approved technology choices.
The `planned` Compose profile prevents a default `docker compose up` from starting
them. The web and API commands deliberately exit with a message because their
application artifacts do not exist. Database initialization alone does not make
the system functional. The example environment file is for configuration
validation and must not hold a real credential.

## Application libraries to decide after the SDD

No application packages are installed or declared as project dependencies yet.
If the team selects the candidate Node backend, it will need a web framework,
PostgreSQL client, schema migration tool, request and upload validation, and an
authentication strategy. If the team selects a browser frontend, it will need
its chosen framework and map integration. Those selections should follow the SDD
and SRS; package manifests and lockfiles should be added with actual code.

## Required architecture decisions

1. Confirm the SDD and workflow diagram, including whether web and API are
   separate deployable services.
2. Choose the frontend and backend technologies, database, and photo store.
3. Define authentication, staff roles, API boundaries, and data flow.
4. Choose map provider, report format, record schema, and retention/backup policy.
5. Define build artifacts, health endpoints, startup commands, and production
   secrets before replacing the deliberate stub commands.

The design specification is `Documentation/Design_Specification.tex`. The
repository's existing user manual and snapshot objectives remain planning
documents. This Compose file is only a candidate local topology and must be
reconciled with the architecture owner's SDD before implementation.

## Configuration check

When Docker Compose is available, run from the repository root:

```sh
docker compose --env-file Docker/.env.example -f Docker/docker-compose.yml --profile planned config
```

This checks Compose syntax and interpolation. It does not build, start, or smoke
test an application. Do not run `up` until the SDD is approved and application
images, startup commands, and a local secret are provided.
