# Multi-Region Disaster Recovery on AWS

Bridge, a cross-border money transfer app, runs in two AWS regions. If Ireland goes down, Route 53 sends users to Frankfurt, where a live copy of the database is already waiting. Everything is built with Terraform and deployed through GitHub Actions.

![Architecture](docs/architecture.gif)

## Results

Measured in four failover drills. Details are in [design decisions](docs/design-decisions.md).

| Metric | Result |
|---|---|
| Write recovery (RTO): failure to the first write accepted in Frankfurt | 66 s and 86 s |
| DNS failover: failure to the first response from Frankfurt | 35 to 90 s |
| Replica promotion: promote call to writable | 9 to 20 s |
| Data loss (RPO) | 0 observed, all 37 acknowledged writes found on the promoted database. The design bound is replica lag, 0 to 1 s |

## How it works

- **Normal day.** Users open `dr.qossim005.online`. Route 53 sends them to the load balancer in Ireland, which forwards to Bridge on ECS Fargate. Bridge writes to RDS Postgres over TLS.
- **Replication.** Every change in Ireland is copied to a read replica in Frankfurt within about a second. Bridge's image is copied to Frankfurt's ECR on every push.
- **Failover.** Route 53 checks Ireland's `/health` every 30 seconds. When it fails, DNS sends users to Frankfurt. Frankfurt serves reads straight away and answers writes with `503 read_only_mode` until its database is promoted.
- **Promotion.** `scripts/promote-replica.sh` makes Frankfurt's database writable. It's a manual step on purpose: promotion is one way, so a person should decide.
- **Nothing shared.** Each region has its own secrets, keys and image copy, so Frankfurt never needs anything from Ireland during an outage.

## What each piece does

| Piece | Why it's there |
|---|---|
| Route 53 + health check | Decides which region gets traffic |
| Two regions: eu-west-1 (primary), eu-central-1 (standby) | Two identical copies of the stack |
| VPC with public and private DB subnets | The database has no route to the internet |
| ALB with ACM certificate | HTTPS entry point in each region |
| ECS Fargate task: Bridge + Datadog agent | The app, with monitoring beside it |
| RDS Postgres: primary and cross-region read replica | The data, copied continuously to the standby |
| Secrets Manager + KMS, per region | Each region reads its own secrets, so neither depends on the other |
| ECR, replicated | The standby can start containers without reaching Ireland |
| GitHub Actions + IAM deploy role (OIDC) | Deploys with no stored AWS keys |
| S3 state bucket | Terraform state, versioned and encrypted |
| Datadog | Metrics and traces from both regions |

## Repository layout

```
bootstrap/          state bucket and the GitHub OIDC deploy role (applied once, never destroyed)
envs/global/        DNS zone, certificates, failover records, ECR replication
envs/primary/       eu-west-1: network, ALB, ECS, RDS primary, secrets, ECR
envs/secondary/     eu-central-1: the same stack, with the read replica
modules/            network, app-stack and database, shared by both regions
scripts/            deploy, migrate, verify, teardown, simulate-failure, promote-replica
.github/workflows/  ci (checks on every PR), deploy, teardown
docs/               walkthrough, runbook, design decisions, screenshots
```

Bridge lives in two separate repos: `bridge-backend` (Fastify API, which also serves the web app) and `bridge-frontend` (React).

## Running it

Deploys and teardowns run in GitHub Actions:

1. **Actions → deploy → Run workflow**, then approve the `production` environment. It builds Bridge, applies both regions and global, runs migrations, and checks everything with `verify.sh`. About 10 minutes, or 40 to 60 from scratch.
2. **Actions → teardown → Run workflow** when you're done. Global and bootstrap stay up, so the next deploy is quick.

First-time setup from an empty AWS account is in the [walkthrough](docs/walkthrough.md). Day-to-day commands and fixes are in the [runbook](docs/runbook.md).

## CI/CD and security

- **Checks on every pull request:** shellcheck, actionlint, `terraform fmt` and `validate` here; typecheck, unit tests and an idempotency test against real Postgres in the Bridge repos. `main` only accepts pull requests whose checks are green.
- **No stored AWS keys:** GitHub signs in with OIDC. The deploy role only trusts this repo's `production` environment, matched on the repo's numeric IDs, not just its name.
- **Approval gate:** every deploy and teardown waits for approval, and only runs from `main`.
- **Traceable images:** each image is tagged with both Bridge repos' commit hashes, and ECR tags can't be overwritten.
- **Encrypted database traffic:** Bridge verifies the RDS certificate (`sslmode=verify-full`).

## Observability

The Datadog agent runs as a sidecar in every task. It's marked non-essential, so a monitoring problem can never stop Bridge. Bridge sends APM traces through `dd-trace`, tagged with `env`, `service` and `region`.

![Datadog APM for Bridge](docs/screenshots/datadog-apm.png)

## Screenshots

| | |
|---|---|
| ![](docs/screenshots/app.png)<br>Bridge, served from eu-west-1 | ![](docs/screenshots/verify-sh.png)<br>`verify.sh` passing in the deploy workflow |
| ![](docs/screenshots/ecs-primary.png)<br>ECS in Ireland | ![](docs/screenshots/ecs-secondary.png)<br>ECS in Frankfurt |
| ![](docs/screenshots/rds-primary.png)<br>RDS primary | ![](docs/screenshots/rds-replica.png)<br>Read replica in Frankfurt |
| ![](docs/screenshots/route53-failover.png)<br>Failover records | ![](docs/screenshots/route53-health.png)<br>Health check |
| ![](docs/screenshots/db-drill-probe.png)<br>Failover drill probe | ![](docs/screenshots/datadog-query-region.png)<br>Datadog metrics by region |

## Known limits and next steps

- **State lives in Ireland.** An outage there would block `terraform apply`. Replicating the state bucket to Frankfurt would fix it.
- **Promotion is manual,** by design. Automating it safely is the next step towards a faster RTO.
- **The deploy role is broad** (AdministratorAccess), guarded by OIDC and the approval gate. Next: a least-privilege policy generated by IAM Access Analyzer from real deploys.
- **The database password is in Terraform state** (an encrypted, private bucket). Next: write-only arguments or IAM database authentication.
- **Failback after promotion is a rebuild,** not reverse replication.

## Cost

The stack is torn down when not in use. While it's down, about $4 a month remains: the Route 53 zone and health check, and two small secrets.