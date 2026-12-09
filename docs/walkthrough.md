# Walkthrough: from an empty AWS account to a working failover

Follow these steps in order. Each one says what it does and why. Commands run from the `project-a` folder in WSL, unless the step says otherwise.

## 0. What you need

- **AWS account** with a CLI profile called `dr-project` that has admin rights (used for the one-time setup).
- **Terraform 1.15.5**, the AWS CLI, Docker and the GitHub CLI (`gh`).
- **A domain in Route 53.** This project uses the parent zone `qossim005.online` and creates `dr.qossim005.online` under it.
- **Three GitHub repos** cloned side by side:

  ```
  vscode/
  ├── multi-region-disaster-recovery/project-a   (this repo)
  ├── bridge-backend                             
  └── bridge-frontend                            
  ```
- **A Datadog account** (the EU site, `datadoghq.eu`) for the agent and APM.

> **Using your own account?** Change the account ID in the four `backend.tf` files (`dr-project-tfstate-<account id>`), the domain in `envs/global/terraform.tfvars`, and `github_repo` in `bootstrap/variables.tf` (see step 1).

WSL's clock drifts after Windows sleeps, which makes AWS reject requests. Before working, run `sudo hwclock -s`.

## 1. Bootstrap: state bucket and deploy role (once, never destroyed)

**What:** the S3 bucket that holds every Terraform state, and the IAM role GitHub Actions uses to deploy.

**Why first:** every other part stores its state in this bucket.

The bucket can't hold its own state before it exists, so create it with local state first, then move the state into it:

```bash
cd bootstrap
mv backend.tf backend.tf.off
terraform init && terraform apply
mv backend.tf.off backend.tf
terraform init -migrate-state      # answer yes
cd ..
```

**GitHub's OIDC provider:** an AWS account can have only one per URL, and Terraform reads the existing one. If `aws iam list-open-id-connect-providers --profile dr-project` doesn't list `token.actions.githubusercontent.com`, create it first:

```bash
aws iam create-open-id-connect-provider --profile dr-project \
  --url https://token.actions.githubusercontent.com --client-id-list sts.amazonaws.com
```

**The repo's IDs:** GitHub's OIDC token names the repo as `owner@id/name@id`, and the role's trust policy must match it exactly. Get the two IDs and set `github_repo` in `bootstrap/variables.tf`:

```bash
gh api users/<owner> --jq .id
gh api repos/<owner>/<repo> --jq .id
```

Then copy the role ARN for step 4:

```bash
terraform -chdir=bootstrap output github_deploy_role_arn
```

## 2. Global, first time only (stays up)

**What:** the `dr.` hosted zone and its delegation, a certificate in each region, and ECR replication.

**Why targeted:** global's failover records point at load balancers that don't exist yet, and ECR replication must exist before the first image is pushed.

```bash
terraform -chdir=envs/global init
terraform -chdir=envs/global apply \
  -target=aws_ecr_replication_configuration.api \
  -target=aws_route53_record.dr_delegation \
  -target=aws_acm_certificate_validation.primary \
  -target=aws_acm_certificate_validation.secondary
```

After this, every deploy applies global in full.

## 3. Datadog API key (once, never destroyed)

**What:** the key the Datadog agent uses, saved as a secret in **both** regions.

**Why outside Terraform:** the key never lands in code or state, and it survives teardown. Each region reads its own copy, so the standby never depends on Ireland.

```bash
read -rs DD_API_KEY            # paste the key; nothing shows
for r in eu-west-1 eu-central-1; do
  aws secretsmanager create-secret --profile dr-project --region "$r" \
    --name dr-project/datadog-api-key --secret-string "$DD_API_KEY"
done
unset DD_API_KEY
```

Deploys fail with `couldn't find resource` if this secret is missing in either region.

## 4. GitHub setup

**In this repo** (Settings):

1. **Environments → New environment → `production`:**
   - Required reviewers: you
   - Deployment branches: `main` only
   - Secret `BRIDGE_REPOS_TOKEN`: a fine-grained token with **Contents: Read-only** on the two Bridge repos
   - Variable `AWS_DEPLOY_ROLE_ARN`: the ARN from step 1
2. **Rules → Rulesets → New branch ruleset** for the default branch:
   - Require a pull request (0 approvals)
   - Require the checks `ShellCheck & Actionlint` and `Terraform Format & Validate`
   - Block force pushes
3. **General → Pull Requests:** allow squash merging only.

**In `bridge-backend`:** add the same `BRIDGE_REPOS_TOKEN` as a repository secret. Its CI builds the image, which pulls in the frontend repo.

## 5. First deploy

**Actions → deploy → Run workflow → approve `production`.** From scratch this takes 40 to 60 minutes, mostly the two databases.

What it runs:

1. `deploy.sh`
   - Tags the image with both Bridge repos' commits.
   - Creates the ECR repo, then builds and pushes the image.
   - Waits until Frankfurt holds the identical image.
   - Applies primary, then secondary, then global.
   - Waits until both ECS services are stable.
2. `migrate.sh`: creates the `transfers` table with a one-off ECS task in Ireland. The replica gets it through replication.
3. `verify.sh`: 8 checks.
   - Both regions are healthy.
   - A write through the domain lands in Ireland.
   - Frankfurt reads it back.
   - Frankfurt refuses writes.
   - Both regions run the same image.

The order matters:
- Secondary replicates primary's database and takes its password from primary's outputs.
- Global points DNS at both load balancers.

## 6. Check it

- Open `https://dr.qossim005.online`. The region pill shows `eu-west-1`.
- The deploy run's **verify.sh** step shows 8 PASS lines.
- In Datadog, **APM → Services** shows `bridge`, tagged by region.

## 7. Failover drill (from your laptop)

```bash
scripts/simulate-failure.sh fail      # scales Ireland's service to 0
```

Refresh the site. Within about 35 to 90 seconds, the pill flips to `eu-central-1`. Reads work there, and writes return `503 read_only_mode`.

**To test writes too:** run `scripts/promote-replica.sh`. Promotion is **one way**: afterwards the stack has to be torn down and rebuilt.

**Without promoting, put Ireland back:**

```bash
scripts/simulate-failure.sh restore   # Ireland serves again within about a minute
```

The measured results and the method are in [design decisions](design-decisions.md).

## 8. Teardown

**Actions → teardown → Run workflow → approve.** It destroys Frankfurt first (a replica must go before its source), then Ireland, and lists any leftovers, which should all print `[]`.

**What stays on purpose** (about $4 a month):
- bootstrap
- global (DNS zone, health check, certificates)
- the two Datadog secrets

## 9. Everyday changes

```bash
git switch main && git pull
git switch -c feat/<change>
# edit, then check locally:
terraform fmt -recursive
shellcheck -S warning scripts/*.sh
git add <files> && git commit -m "<one line>"
git push -u origin feat/<change>
```

Open a pull request. The two checks must go green before **Squash and merge**. Then run **deploy**.

## 10. When something fails

| Symptom | Fix |
|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The token's `sub` doesn't match the trust policy. Check `github_repo` uses the `owner@id/name@id` form (step 1) and that the environment is named `production` |
| `Permission denied` (exit 126) running a script on GitHub | Git doesn't mark it executable: `git update-index --chmod=+x scripts/<name>.sh` |
| `couldn't find resource` for `dr-project/datadog-api-key` | Create the secret in the missing region (step 3) |
| `Error acquiring the state lock` | Another run holds it. If none is running: `terraform -chdir=envs/<env> force-unlock <lock id>` |
| `Invalid workflow file` | YAML error. Check locally: `docker run --rm -v "$(pwd):/repo" -w /repo rhysd/actionlint:latest` |
| `terraform fmt` check fails | Run `terraform fmt -recursive` from the repo root, then commit |
| `UnknownError` with an empty `RequestID` | WSL clock drift: `sudo hwclock -s` |

More symptoms and fixes are in the [runbook](runbook.md).