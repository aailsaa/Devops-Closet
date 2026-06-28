# Day 2 runbook

Use this runbook during live presentation/chaos defense as your primary
diagnosis flow. Start with the quick triage, then jump to the matching symptom
section below.

## Chaos defense quick triage (first 2 minutes)

1. **Confirm scope and blast radius**

```bash
kubectl get nodes
kubectl get pods -A
kubectl get ingress -A
```

2. **Check current pipeline state (if chaos happened during promotion)**
- Open the latest Promotion workflow run and identify the first failed step.
- If failure is terraform/apply related, use the matching section in
  "Common issues from recent runs".

3. **Check app + platform health quickly**

```bash
kubectl get pods -n dev
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

4. **If user-facing outage is reported, prove/measure impact**
- Run HTTP probe (or show recent probe output) to distinguish brief blips vs a
  sustained outage before applying fixes.

## Common issues from recent runs (symptom -> diagnosis -> fix)

### 1) UAT not running after merge / RC confusion

**Symptom**
- Dev runs, UAT appears skipped or unexpectedly absent.

**Diagnosis**
- Workflow now sequences `uat` after `dev` in the same run.
- UAT trigger condition depends on merge commit message pattern or RC marker.

**Fix**
- Use merge commit (contains "Merge pull request"), or ensure squash title
  starts with `RC`/`RC1`.
- For one-off recovery, run `workflow_dispatch` target `uat`.

### 2) EKS apply fails with downgrade error (1.32 -> 1.31)

**Symptom**
- Terraform/AWS error indicates cluster version downgrade is not allowed.

**Diagnosis**
- Live cluster is on a newer minor than requested variable.

**Fix**
- Keep `eks_cluster_version` at or above live version (currently 1.32 in env
  defaults), then re-apply.

### 3) Migrate step says "Job is not fresh ... skipping long wait"

**Symptom**
- CI migrate step exits quickly with stale-age skip text.

**Diagnosis**
- No new migrate Job was created for this run (usually no effective schema
  change for that environment revision).

**Fix**
- If you expected a schema rollout, confirm `schema.sql` actually changed in
  the deployed commit and Terraform apply included `module.eks_app`.
- If needed for demonstration, force replacement:
  `terraform apply -replace='module.eks_app.kubernetes_job.migrate[0]'`.

### 4) `kubectl logs -f` times out for migrate

**Symptom**
- `error: timed out waiting for the condition` while following job logs.

**Diagnosis**
- Commonly no running pod exists to attach to yet, or the pod completed and was
  garbage-collected.

**Fix**
- Correct command format and wait for pod lifecycle:
  `kubectl logs -n <ns> job/migrate -f --all-containers=true --pod-running-timeout=5m`
- Watch pods in another terminal:
  `kubectl get pods -n <ns> -l job-name=migrate -w`

### 5) `job/migrate-f` typo or bad namespace variable

**Symptom**
- Logs command fails unexpectedly even though Job exists.

**Diagnosis**
- `job/migrate-f` is parsed as wrong resource name.
- Or shell typo like `export NS=devkubectl ...` causes broken `$NS`.

**Fix**
- Use `job/migrate` with `-f` as separate flag.
- Set namespace on its own line: `export NS=dev`.

### 6) `terraform-k8s-import-guard.sh` shows many "skip ... not in cluster"

**Symptom**
- Output lists skip lines for Deployments/Services/Namespaces in qa/uat.

**Diagnosis**
- Normal on first/cold apply: script only imports already-existing objects into
  state; missing objects are expected before full apply creates them.

**Fix**
- Continue apply unless there is a real error afterward.

### 7) ECR build/push takes too long or appears hung

**Symptom**
- Buildx push stalls/very slow on image publish.

**Diagnosis**
- BuildKit attestations/provenance can add overhead/compat issues.

**Fix**
- Keep provenance disabled and no default attestations in CI build step
  (`--provenance=false`, `BUILDX_NO_DEFAULT_ATTESTATIONS=1`).

### 8) Script fails with shell variable/unbound error

**Symptom**
- Bash exits on unset variable (for example progress timer variable mismatch).

**Diagnosis**
- `set -u` catches variable name inconsistencies.

**Fix**
- Use consistently named variables (already patched in canary split verifier).
- Re-run after script update from main branch.

## Scenario A: Node OS/security patching with no downtime

Goal: update worker nodes/AMI release while keeping app endpoints available.

1. **Pre-check health**

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get ingress -A
```

2. **Increase temporary headroom** (avoid scheduling pressure during rollout)

```bash
AWS_REGION=us-east-1 ./infra/scripts/eks-burst-scale.sh claiset-qa claiset-qa-default 1 4 6
```

3. **Apply EKS/nodegroup update** (Terraform)

```bash
cd infra/envs/qa
terraform init \
  -backend-config="bucket=${TF_STATE_BUCKET}" \
  -backend-config="key=envs/qa/terraform.tfstate" \
  -backend-config="region=${AWS_REGION}" \
  -backend-config="dynamodb_table=${TF_LOCK_TABLE}" \
  -backend-config="encrypt=true"
terraform apply
```

If apply fails with **state lock** after cancelling CI, see [failure-playbook.md §1](failure-playbook.md#1-terraform-state-lock-error) (do not unlock while another apply is running).

4. **Observe rollout**

```bash
kubectl get nodes -w
kubectl get pods -A -w
```

Narration points:
- new nodes join before old nodes leave
- workloads keep replicas Ready
- Ingress endpoint remains reachable during rotation

5. **Scale back down for cost**

```bash
AWS_REGION=us-east-1 ./infra/scripts/eks-burst-scale.sh claiset-qa claiset-qa-default 1 2 6
```

## Scenario B: DB schema change rollout

Goal: safely deliver a schema update with application code.

1. **Create additive migration first** (`app/cmd/migrate/schema.sql`), e.g. add nullable column / new table.
2. **Ship app code that can read/write both old and new schema shape during transition.**
3. **Deploy normally**: Terraform replaces `job/migrate` when schema hash changes; new Job applies migration for that env.
4. **Verify migration success and app health**

```bash
kubectl get jobs -n qa
kubectl logs -n qa job/migrate
kubectl get pods -n qa
```

Live-watch variant:

```bash
kubectl get pods -n qa -l job-name=migrate -w
kubectl logs -n qa job/migrate -f --all-containers=true --pod-running-timeout=5m
```

5. **Rollback story (narration)**
- if app deploy fails but migration succeeded, roll app image back first
- prefer backward-compatible migrations; avoid destructive drops in same release
- do cleanup (drop old columns) in a later release window

## Scenario C: Alert email drill (Alertmanager)

Prereqs: `ENABLE_OBSERVABILITY=true` and `ALLOW_COSTLY_RUNS=true` in GitHub Variables
so the stack applies; Alertmanager needs `ALERTMANAGER_EMAIL_TO` and
`ALERTMANAGER_SMTP_SMARTHOST` secrets (plus user/password if your SMTP requires
auth). Prometheus/Alertmanager pods must be **Running** (not Pending); scale the
dev nodegroup up if Grafana/Alertmanager stayed Pending after a cost pause.

The drill script breaks **readiness** on one backend Deployment (keeps replicas
≥ 1) so `ClaisetBackendPodNotReady` stays true for **10 minutes**, then restores
the probe path and replica count:

```bash
bash infra/scripts/alert-drill.sh trigger
# wait >= 10 minutes, check inbox/spam
bash infra/scripts/alert-drill.sh revert
```

If the alert **fires** in Prometheus/Grafana but **no email** arrives, check
Alertmanager logs for SMTP errors:

```bash
kubectl -n monitoring logs statefulset/alertmanager-kube-prometheus-stack-alertmanager -c alertmanager --tail=80
```

**Gmail (`535 5.7.8 Username and Password not accepted`)** means SMTP auth failed
in the cluster (not a missing alert). Fix GitHub **Secrets** used by Promotion:

- `ALERTMANAGER_SMTP_SMARTHOST` — typically `smtp.gmail.com:587`
- `ALERTMANAGER_SMTP_USER` — full Gmail address (same account that owns the app password)
- `ALERTMANAGER_SMTP_PASSWORD` — a **Google App Password** (16 characters), not your normal login password
- `ALERTMANAGER_SMTP_FROM` — allowed sender (often same as user)
- `ALERTMANAGER_EMAIL_TO` — destination inbox

Then run **dev Terraform apply** again (Promotion or local apply) so Helm reloads
Alertmanager with the new secrets. Local shell env vars do **not** change the
running Alertmanager pod unless you re-apply with those values.
