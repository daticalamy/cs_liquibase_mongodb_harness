# Liquibase Secure + MongoDB + Harness POC

A Build → Approve → Deploy pipeline where **MongoDB GridFS is the artifact repository**.

```
 Git repo ──► BUILD (local runner on VM)                    DEPLOY (local runner on VM)
              1. liquibase flow build-flow.yaml               1. resolve version (input or "latest")
                 - checks run (changelog scope)               2. mongofiles get  ──► verify SHA-256
                 - validate / status vs DEV DB                3. liquibase flow deploy-flow.yaml
              2. tar.gz changelog+flows+checks                   - connect, status, update, history
              3. mongofiles put ─────────┐                    4. $push deployment record
              4. insert releases doc     │                           ▲
                                         ▼                           │
                         MongoDB  lb_artifacts.fs.files / fs.chunks  │
                                  lb_artifacts.releases  ────────────┘
```

Three logical databases (can all live on one cluster for the POC):

| Purpose | Example DB name | Harness secret |
|---|---|---|
| Artifact store (GridFS + `releases`) | `lb_artifacts` | `mongo_artifact_store_uri` (**no** DB name in the URI) |
| Dev DB, used by Build for validate/status | `poc_dev` | `mongo_dev_url` (DB name **in** the URI) |
| Deploy target | `poc_app` | `mongo_target_url` (DB name **in** the URI) |

---

All steps run as containers on **cs-projects.liquibase.net**: the Harness **Docker delegate** talks
to Harness (outbound HTTPS only), and the **Harness Docker Runner** on the same VM starts the step
containers. MongoDB only has to accept connections from that one VM.

## Step 0 – Prepare cs-projects.liquibase.net (delegate + Docker Runner)

Local (Docker) build infrastructure has three requirements on Linux:
- the delegate container must run with `--net=host`
- the delegate must have the tag `linux-amd64` (or `linux-arm64`, matching the VM)
- exactly one Docker Runner runs on the same VM, paired with that delegate

### 0a. Install the delegate (latest version, host networking)

1. In Harness: **Project LiquibaseSecureMongoDB → Project Settings → Delegates → New Delegate → Docker**
   (or at account level if you want to share it across projects). Name it e.g. `cs-projects-docker`.
   Copy the generated `docker run` command; it already contains the latest image tag and your token.
2. On the VM, note and remove the old delegate:
   ```bash
   docker ps --format '{{.Names}}  {{.Image}}'      # find the old delegate container
   docker rm -f <old-delegate-container>
   ```
3. Run the copied command with two additions — `--net=host` on the first line and the tag:
   ```bash
   docker run -d --restart=always --cpus=1 --memory=2g --net=host \
     --name cs-projects-docker \
     -e DELEGATE_NAME=cs-projects-docker \
     -e DELEGATE_TAGS="linux-amd64" \
     -e NEXT_GEN="true" \
     -e DELEGATE_TYPE="DOCKER" \
     -e ACCOUNT_ID=<from Harness> \
     -e DELEGATE_TOKEN=<from Harness> \
     -e MANAGER_HOST_AND_PORT=https://app.harness.io \
     harness/delegate:<latest tag from Harness>
   ```
   (Use the exact values from the Harness-generated command; the block above just shows where the
   two additions go. `--restart=always` keeps it up after reboots.)
4. Wait until the delegate shows **Connected** in Harness. If the old delegate had other tags or
   was referenced by name in connectors/selectors, re-add those.
5. *(Optional but recommended)* Turn on automatic upgrades for the Docker delegate — Harness doesn't
   enable this by default for Docker installs. The delegate page in Harness shows the upgrader
   `docker run` command (it mounts `/var/run/docker.sock` and runs hourly).

### 0b. Install the Harness Docker Runner as a service

```bash
# pick the asset matching the VM (uname -m: x86_64 → amd64, aarch64 → arm64)
sudo mkdir -p /opt/harness && cd /opt/harness
sudo curl -fL -o harness-docker-runner \
  https://github.com/harness/harness-docker-runner/releases/latest/download/harness-docker-runner-linux-amd64
sudo chmod +x harness-docker-runner

sudo tee /etc/systemd/system/harness-docker-runner.service >/dev/null <<'UNIT'
[Unit]
Description=Harness Docker Runner
After=docker.service
Requires=docker.service

[Service]
WorkingDirectory=/opt/harness
ExecStart=/opt/harness/harness-docker-runner server
Restart=always

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload
sudo systemctl enable --now harness-docker-runner
sudo systemctl status harness-docker-runner --no-pager
```

If the `releases/latest/download/...` URL 404s, open
https://github.com/harness/harness-docker-runner/releases and copy the Linux asset name for the
newest release.

### 0c. Sanity check from the VM

```bash
docker pull liquibase/liquibase-secure:latest && docker pull mongo:8.0
docker run --rm mongo:8.0 mongosh "<artifact-store URI>" --quiet --eval 'db.runCommand({ping:1})'
```
If the ping works here, the pipeline steps will reach MongoDB too.

## Step 1 – Get MongoDB ready

1. Any MongoDB 6/7/8 (Atlas or self-managed).
2. Create a DB user with `readWrite` on `lb_artifacts`, `poc_dev` and `poc_app`.
3. **Network access:** allowlist only the public IP of cs-projects.liquibase.net
   (`curl -s https://checkip.amazonaws.com` on the VM). If MongoDB is on the same private network,
   nothing to open.
4. Note your connection strings, e.g.
   - artifact store: `mongodb+srv://lbpoc:PASS@cluster0.xxxx.mongodb.net/?retryWrites=true&w=majority`
   - dev: `mongodb+srv://lbpoc:PASS@cluster0.xxxx.mongodb.net/poc_dev?retryWrites=true&w=majority`
   - target: `mongodb+srv://lbpoc:PASS@cluster0.xxxx.mongodb.net/poc_app?retryWrites=true&w=majority`

## Step 2 – Put this repo in Git

Push this folder to GitHub (or Harness Code Repository) as `liquibase-mongodb-poc`, branch `main`.

If you use GitHub: in Harness, **Project LiquibaseSecureMongoDB → Project Settings → Connectors → New
Connector → GitHub**, with a PAT stored as a Harness secret. Choose
either **"Connect through Harness Platform"** or **"Connect through a Harness Delegate"** (pick
`cs-projects-docker`); both work. Note the connector id.

If you use Harness Code: create the repo under the project and push to it; delete the
`connectorRef` line in `.harness/pipeline.yaml`.

## Step 3 – Create secrets

**Project Settings → Secrets → New Secret → Text** (Harness Built-in Secret Manager):

| Secret id | Value |
|---|---|
| `liquibase_license_key` | Your Liquibase Secure license key |
| `mongo_artifact_store_uri` | Artifact-store URI (no DB path) |
| `mongo_dev_url` | Dev URI incl. `/poc_dev` |
| `mongo_target_url` | Target URI incl. `/poc_app` |

## Step 4 – Create the pipeline

1. **Pipelines → Create a Pipeline → Inline**, name `liquibase-mongodb-poc`.
2. Switch to **YAML** view, paste `.harness/pipeline.yaml`.
3. Fix the `REPLACE_ME` values (`orgIdentifier`, `connectorRef`, `repoName`). Save.

The pipeline uses `account.harnessImage`, Harness's built-in anonymous Docker Hub connector, to pull
`liquibase/liquibase-secure` and `mongo:8.0`. If your account doesn't have it, create a Docker Registry
connector to `https://index.docker.io/v2/` (anonymous) and use its id instead.

## Step 5 – Run it

1. **Run** → leave `artifactVersion = latest`, `targetEnv = poc`.
2. **Build** runs policy checks + validate, then stores `lb-artifact-<sequenceId>.tar.gz` in GridFS.
   The first run creates `checks/liquibase.checks-settings.conf` with default checks; it's packaged
   in the artifact (see Step 7 to commit and tune it).
3. **Approve** the gate.
4. **Deploy** pulls the artifact back from GridFS, verifies the checksum and runs `update`.

Verify in `mongosh`:

```js
use lb_artifacts
db.releases.find().sort({createdAt:-1}).limit(1).pretty()   // metadata + deployments[]
db.fs.files.find({}, {filename:1, length:1, uploadDate:1})  // the stored artifacts
use poc_app
db.DATABASECHANGELOG.find().sort({ORDEREXECUTED:1})          // Liquibase tracking
db.customers.getIndexes()
```

## Step 6 – Demo scenarios

- **Redeploy an older artifact:** Run pipeline → *Run specific stages* → select only **Deploy**,
  set `artifactVersion` to an earlier sequence id. Proves deploys come only from the stored artifact.
- **Policy gate fails the build:** raise a check's severity (Step 7), then add a changeset without a
  `comment` or `labels` and push; Build fails and nothing is published.
- **Immutability:** rerunning publish for an existing version aborts.
- **Tamper detection:** edit a byte in `fs.chunks` for a version and deploy it; the SHA-256 check fails.

## Step 7 – Tune policy checks (recommended)

Locally, with Liquibase Secure + the MongoDB extension installed:

```bash
liquibase checks show   --checks-settings-file=checks/liquibase.checks-settings.conf
liquibase checks enable --checks-settings-file=checks/liquibase.checks-settings.conf --check-name=ChangesetCommentCheck
liquibase checks enable --checks-settings-file=checks/liquibase.checks-settings.conf --check-name=ChangesetLabelCheck
liquibase checks customize --checks-settings-file=checks/liquibase.checks-settings.conf --check-name=ChangesetCommentCheck   # set severity to fail
```

Commit `checks/liquibase.checks-settings.conf`. Only changelog-scoped checks apply to MongoDB; the
regex-based custom checks from the Liquibase policy-check library (for example ones blocking
`deleteMany`/`updateMany`) are a good Mongo-specific addition.

---

## Pinning the pipeline to this VM

Local infrastructure is routed to delegates by the `linux-amd64` tag. If any other delegate in the
account has the same tag, add a selector so jobs can't land elsewhere — in the pipeline YAML under
`pipeline:` add:
```yaml
  delegateSelectors:
    - cs-projects-docker
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| Permission denied writing `/harness` in the Liquibase step | Add `runAsUser: "0"` under that step's `spec` |
| Unknown change type `createCollection` | MongoDB extension not loaded; check `liquibase --version` output lists it |
| `mongofiles: --db and URI database conflict` | Remove the DB name from `mongo_artifact_store_uri` |
| Timeouts connecting to MongoDB | VM's public IP not in the Atlas access list; test with the Step 0c ping |
| Stage hangs at "Initialize" / "no eligible delegate" | Delegate missing `--net=host` or the `linux-amd64` tag, or the runner service isn't running (`systemctl status harness-docker-runner`) |
| Builds fail when two run at once | VM short on CPU/RAM; the delegate alone reserves ~0.5 CPU / 1.5 GB |
| Changesets re-run in Deploy that ran before | Liquibase must run from the same relative root in all environments (`changelog/changelog-root.yaml`) |
