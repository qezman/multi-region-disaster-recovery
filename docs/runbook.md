# Runbook

Day-to-day use. For first-time setup from an empty AWS account, follow the [walkthrough](walkthrough.md).

The app is Bridge, which lives in its own repos beside this one: `bridge-backend` (the API, which also serves the web app) and `bridge-frontend`. Commit both before deploying, because the image tag is built from their commits.

## Every session (GitHub Actions)

1. **Actions → deploy → Run workflow**, then approve `production`. It runs `deploy.sh`, `migrate.sh` and `verify.sh`. About 10 minutes with global already up, or 40 to 60 from scratch.
2. Check the **verify.sh** step shows 8 PASS lines.
3. At the end of the day: **Actions → teardown → Run workflow**, then approve. The last step should print `[]` on every line.

Only one deploy or teardown at a time, because both work on the same Terraform state.

## Laptop fallback

Use this when GitHub Actions is unavailable, or when debugging. It runs from `project-a` in WSL, with the `dr-project` AWS profile.

```bash
sudo hwclock -s       # WSL's clock drifts after Windows sleeps, which breaks AWS requests
scripts/deploy.sh
scripts/migrate.sh    # safe to rerun
scripts/verify.sh
scripts/teardown.sh   # end of the day
```

On the laptop, Terraform asks you to type `yes` at every apply and destroy. In GitHub Actions it approves automatically, because you've already approved the run.

## What the scripts do

| Script | What it does |
|---|---|
| `deploy.sh` | Builds Bridge into one image, tagged with both repos' commits (`TAG=v5` to override), and pushes it unless it's already in ECR. Waits until eu-central-1 has the identical image, applies primary, secondary and global, then waits until both ECS services are stable |
| `migrate.sh` | Runs Bridge's migrations as a one-off ECS task in primary. The standby gets the table through replication |
| `verify.sh` | Health in both regions, a write through the domain, the standby reading it back, the standby refusing writes, and both regions on the same image |
| `teardown.sh` | Destroys secondary, then primary, then checks for leftover databases and load balancers |
| `simulate-failure.sh fail\|restore` | Scales primary's ECS service to 0 or back to 1, for failover drills |
| `promote-replica.sh` | Makes the standby database writable. One way: afterwards, tear down and rebuild |

## Why this order

- **Primary before secondary:** secondary replicates primary's database and takes the password from primary's outputs.
- **Secondary before global:** global points DNS at both load balancers.
- **Teardown in reverse:** a replica must be destroyed before its source.
- **Global and bootstrap stay up:** they hold DNS, certificates, the deploy role and every state file.

## Running Terraform by hand

Primary and secondary need the image tag: `terraform -chdir=envs/primary plan -var image_tag=<tag>`. The tag is shown at the top of every deploy run.

## After teardown

Expected leftovers:
- the eu-central-1 ECR repo (created by replication, not Terraform)
- KMS keys pending deletion for 7 days (not billed)
- the two Datadog API key secrets
- everything in `global` and `bootstrap`

## When something fails

| Symptom | Cause | Fix |
|---|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | GitHub's token doesn't match the deploy role's trust policy | `github_repo` in `bootstrap/variables.tf` must use the `owner@id/name@id` form, and the environment must be named `production` |
| `Permission denied` (exit 126) on GitHub | git doesn't mark the script as executable | `git update-index --chmod=+x scripts/<name>.sh`, then commit |
| `couldn't find resource` for `dr-project/datadog-api-key` | the Datadog secret is missing in one region | create it there (walkthrough step 3) |
| `Invalid workflow file` | a YAML error in a workflow | check locally: `docker run --rm -v "$(pwd):/repo" -w /repo rhysd/actionlint:latest` |
| `Apply cancelled` (laptop) | the prompt got something other than `yes` | rerun the script; finished steps show no changes |
| `bridge-backend` or `bridge-frontend` `has uncommitted changes` | the image tag is both repos' commits | commit, or `TAG=v5 scripts/deploy.sh` |
| `eu-central-1 doesn't have the same ... image` | ECR replication missing or slow | make sure `envs/global` is applied, then rerun |
| `UnknownError` with an empty `RequestID` | network blip or WSL clock drift | `sudo hwclock -s`, then rerun |
| `Error acquiring the state lock` | another run holds it, or an old run left it | wait; if nothing is running, `terraform -chdir=envs/<env> force-unlock <lock id>` |
| `Unsupported attribute` on `terraform_remote_state` | an env ran before the one it reads | follow the order above |
| `Apply envs/primary first, then secondary` | secondary planned before primary had its `db_password` output | apply primary first |
| ECS tasks fail with `AccessDeniedException` right after an apply | IAM changes take up to a minute to reach ECS | wait; ECS retries by itself |
| `already exists` on apply | leftovers from a destroy that stopped halfway | `terraform state list`, then import the resource or delete it in the console |
| `verify.sh` fails on the standby read | replication lag, or the secondary task is still starting | wait a minute and rerun |