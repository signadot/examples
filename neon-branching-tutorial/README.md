# Neon Database Branching: A Postgres Branch for Every Sandbox

This example gives every [Signadot](https://www.signadot.com/?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon)
sandbox its own [Neon](https://neon.com) database branch. When a sandbox starts, the
[`neon-branch` resource plugin](https://github.com/signadot/plugins/tree/main/neon) branches the
shared Neon database in a few seconds and gives the branch's connection string to the sandbox's
copy of your service. The sandbox reads and writes its branch, everyone else keeps using `main`,
and the branch is deleted with the sandbox.

> **Step-by-step tutorial:** [Neon Database Branching for Every Sandbox](https://www.signadot.com/docs/tutorials/neon-database-branching?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon)
> explains how this example works and walks through every step.

```mermaid
flowchart LR
  client[curl] -->|users-api preview URL| fork["users-service<br/>(sandbox)"]
  base["users-service<br/>(baseline)"] --> main[("main<br/>branch")]
  fork -->|"DATABASE_URL from<br/>plugin output"| branch[("signadot/my-feature/…<br/>branch")]
  main -.->|copy-on-write| branch
  plugin["neon-branch<br/>resource plugin"] -.->|"create on sandbox start<br/>delete with the sandbox"| branch
```

## When you need a database branch

A sandbox forks only the services you change, so by default it shares the baseline's database.
That stops working when the change is to the data itself:

| You're testing | On a shared database | On a branch |
| --- | --- | --- |
| A schema migration | Every service and sandbox sees it at once | Only your sandbox sees it |
| Code that writes or deletes rows | Your test data changes other people's results | Writes land only in your branch |
| Tests that need known seed data | Someone else changes it mid-run | The branch starts from `main`'s data |
| Several pull requests or coding agents at once | They overwrite each other's data | Each sandbox has its own branch |

A Neon branch is a copy-on-write clone of its parent: it has `main`'s schema and rows from the
start, takes seconds to create whatever the database's size, and stores only what changes.

## How it works

This tutorial uses the `neon-branch` resource plugin from
[signadot/plugins](https://github.com/signadot/plugins/tree/main/neon). When a sandbox that
requests it starts, the plugin's create step:

1. Creates a branch named `signadot/<sandbox>/<resource>-<routing key>` from `main`, with its
   own compute.
2. Gets the branch's connection string for the `neondb` database.
3. Outputs it, along with a pooled connection string, the host, and the branch's ID and name.

The sandbox spec ([`users-sandbox.yaml`](users-sandbox.yaml)) passes the connection string to
the forked `users-service` as `DATABASE_URL`. The service ([`app.js`](pkg/users-service/app.js))
has no Signadot code: it connects to whatever `DATABASE_URL` names. When the sandbox is deleted,
the plugin's delete step deletes the branch.

The plugin comes in two implementations with the same parameters and outputs:
[`plugin.yaml`](https://github.com/signadot/plugins/blob/main/neon/plugin.yaml) calls the Neon API
from Node.js and installs nothing, and
[`plugin-neonctl.yaml`](https://github.com/signadot/plugins/blob/main/neon/plugin-neonctl.yaml)
runs the `neonctl` CLI. This tutorial installs the first, and
[step 8](#8-optional-compare-the-neonctl-implementation) runs the second next to it to compare
their speed.

## Before you begin

- A local Kubernetes cluster that can run an image you build, such as minikube or kind, with the
  [Signadot Operator](https://www.signadot.com/docs/installation/signadot-operator?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon)
  installed.
- The [Signadot CLI](https://www.signadot.com/docs/getting-started/installation/signadot-cli?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon),
  logged in with `signadot auth login`, and a Signadot
  [API key](https://www.signadot.com/docs/guides/admin/api-keys?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon)
  to call the sandbox's preview URL. An admin issues keys in the dashboard, under
  **Admin > Service Accounts**.
- A [Neon account](https://console.neon.tech/signup), a
  [Neon API key](https://neon.com/docs/manage/api-keys#create-a-personal-api-key), and the
  [`neonctl`](https://neon.com/docs/reference/neon-cli) CLI logged in with `neonctl auth`.
- `kubectl`, Docker, `make`, `git`, `jq` and `psql`.

## 1. Create the Neon database

Clone this repository, create a Neon project, and load the `users` table with three seed rows:

```bash
git clone https://github.com/signadot/examples.git
cd examples/neon-branching-tutorial
neonctl projects create --name users-demo
```

```
Project
ID          crimson-sea-96670576
Name        users-demo
Region ID   aws-us-west-2
Created At  2026-12-02T07:08:14Z

Connection URIs
Connection URI
postgresql://neondb_owner:****@ep-wild-frog-bfxh4ope.c-5.us-west-2.aws.neon.tech/neondb?sslmode=require
```

Save the project's ID and the `main` branch's connection string, then run
[`schema.sql`](schema.sql):

```bash
export NEON_PROJECT_ID=crimson-sea-96670576   # your project's ID
export DATABASE_URL=$(neonctl connection-string main --project-id $NEON_PROJECT_ID --database-name neondb)
psql "$DATABASE_URL" -f schema.sql
```

```
CREATE TABLE
INSERT 0 3
```

Run the remaining steps in this same shell: they use `$NEON_PROJECT_ID` and `$DATABASE_URL`.

## 2. Deploy the users service

Build the `users-service` image so that your cluster can run it. On minikube, point Docker at
minikube's daemon first:

```bash
eval $(minikube docker-env)   # minikube only
make build
kind load docker-image signadot/neon-demo-users:latest --name <kind-cluster>   # kind only
```

On any other cluster, push the image to a registry your cluster can pull from, and set `image`
and `imagePullPolicy` in [`k8s/deployment.yaml`](k8s/deployment.yaml).

Store `main`'s connection string in a Secret for the baseline service, and deploy it:

```bash
make setup-db-secret   # reads $DATABASE_URL
make deploy
kubectl rollout status deploy/users-service
kubectl get pods -l app=users-service
```

```
deployment "users-service" successfully rolled out
NAME                             READY   STATUS    RESTARTS   AGE
users-service-768fc8f889-vz56x   2/2     Running   0          14s
```

The pod has two containers: the service, and the Signadot sidecar that routes sandbox requests.

## 3. Install the resource plugin

The `neon-branch` plugin runs in the `signadot` namespace and reads your Neon API key from a
Secret named `neon-api-credentials` there. Create the Secret, clone
[signadot/plugins](https://github.com/signadot/plugins) next to this repository, and install the
plugin:

```bash
export NEON_API_KEY=<your-neon-api-key>
make setup-neon-secret   # reads $NEON_API_KEY

git clone https://github.com/signadot/plugins.git ../../signadot-plugins
signadot resourceplugin apply -f ../../signadot-plugins/neon/plugin.yaml
```

```
Created resource plugin neon-branch@0.0.0
```

## 4. Create a sandbox with its own branch

[`users-sandbox.yaml`](users-sandbox.yaml) requests a branch of `main` from the plugin and gives
its connection string to the forked `users-service`:

```yaml
resources:
  - name: usersDb
    plugin: neon-branch
    params:
      project-id: "@{neon-project-id}"
      parent-branch: "main"
      database-name: "neondb"

forks:
  - forkOf:
      kind: Deployment
      namespace: default
      name: users-service
    customizations:
      env:
        - name: DATABASE_URL
          valueFrom:
            resource:
              name: usersDb
              outputKey: createbranch.connection-string
```

Create the sandbox, replacing `my-cluster` with your cluster's name from `signadot cluster list`:

```bash
signadot sandbox apply -f users-sandbox.yaml \
  --set sandbox-name=my-feature --set cluster=my-cluster --set neon-project-id=$NEON_PROJECT_ID
```

```
Created sandbox "my-feature" (routing key: t61grtq098kp4) in cluster "my-cluster".

Waiting (up to --wait-timeout=3m0s) for sandbox to be ready...
✓ Sandbox status: Ready: All desired workloads are available.

Dashboard page: https://app.signadot.com/sandbox/name/my-feature

SANDBOX ENDPOINT   TYPE   URL
users-api          host   https://users-api--my-feature.preview.signadot.com

The sandbox "my-feature" was applied and is ready.
```

The project now has a branch for the sandbox:

```bash
neonctl branches list --project-id $NEON_PROJECT_ID
```

```
Name                                       ID                       Current State  Created At
signadot/my-feature/usersDb-t61grtq098kp4  br-curly-cell-bf79z885   ready          2026-12-02T07:31:55Z
[default] main                             br-calm-flower-bfjr4873  ready          2026-12-02T07:08:14Z
```

The plugin's create step logs what it did and how long it took:

```bash
signadot logs --sandbox my-feature --resource usersDb --step createbranch -c main | grep -E '^(Created|Branch|neon-branch)'
```

```
Created branch signadot/my-feature/usersDb-t61grtq098kp4 (br-curly-cell-bf79z885) from main
Branch ready: database neondb, role neondb_owner, host ep-wild-wildflower-bf435ln7.c-5.us-west-2.aws.neon.tech
neon-branch timing: implementation=neon-api step=createbranch total=2.4s install=0.0s neon=2.4s
```

## 5. Write test data through the sandbox

The sandbox's preview URL sends requests to its `users-service`, which reads the branch. List the
users, then add one:

```bash
export API_KEY=<your-signadot-api-key>
curl -s -H "signadot-api-key: $API_KEY" https://users-api--my-feature.preview.signadot.com/users | jq -c '.[] | {id, name}'

curl -s -X POST -H "signadot-api-key: $API_KEY" -H 'Content-Type: application/json' \
  -d '{"name": "Sandbox User", "email": "sandbox@test.example"}' \
  https://users-api--my-feature.preview.signadot.com/users | jq -c '{id, name, email}'
```

```
{"id":1,"name":"Alice Johnson"}
{"id":2,"name":"Bob Smith"}
{"id":3,"name":"Carol Williams"}
{"id":4,"name":"Sandbox User","email":"sandbox@test.example"}
```

The branch started with `main`'s three users, and the new user went into the branch.

## 6. Check that `main` didn't change

Query `main` for the new user:

```bash
psql "$DATABASE_URL" -c "SELECT * FROM users WHERE email = 'sandbox@test.example';"
```

```
 id | name | email | created_at
----+------+-------+------------
(0 rows)
```

The baseline service, and every other sandbox, still sees three users. The user exists only in
the sandbox's branch:

```bash
BRANCH=$(neonctl branches list --project-id $NEON_PROJECT_ID -o json |
  jq -r '.[] | select(.name | startswith("signadot/my-feature/")) | .name')
psql "$(neonctl connection-string "$BRANCH" --project-id $NEON_PROJECT_ID --database-name neondb)" \
  -c "SELECT id, name, email FROM users ORDER BY id;"
```

```
 id |      name      |        email
----+----------------+----------------------
  1 | Alice Johnson  | alice@example.com
  2 | Bob Smith      | bob@example.com
  3 | Carol Williams | carol@example.com
  4 | Sandbox User   | sandbox@test.example
(4 rows)
```

## 7. Delete the sandbox

```bash
signadot sandbox delete my-feature
neonctl branches list --project-id $NEON_PROJECT_ID
```

```
Deleted sandbox "my-feature".

Waiting (up to --wait-timeout=5m0s) for sandbox to finish terminating...
✓ Sandbox status: Terminated
Name            ID                       Current State  Created At
[default] main  br-calm-flower-bfjr4873  ready          2026-12-02T07:08:14Z
```

The plugin's delete step deleted the branch. Only `main` is left, unchanged.

## 8. Optional: compare the neonctl implementation

Every create step logs a `neon-branch timing:` line, like the one in step 4. To compare the two
implementations on your cluster, publish the neonctl one next to the Neon API one under its own
version, and create one sandbox with each:

```bash
PLUGIN_DIR=../../signadot-plugins/neon
sed 's/^name: neon-branch$/name: neon-branch@0.0.0-neonctl/' $PLUGIN_DIR/plugin-neonctl.yaml > $PLUGIN_DIR/plugin-neonctl-compare.yaml
signadot resourceplugin apply -f $PLUGIN_DIR/plugin-neonctl-compare.yaml

signadot sandbox apply -f users-sandbox.yaml \
  --set sandbox-name=compare-api --set cluster=my-cluster --set neon-project-id=$NEON_PROJECT_ID
signadot sandbox apply -f users-sandbox-neonctl.yaml \
  --set sandbox-name=compare-neonctl --set cluster=my-cluster --set neon-project-id=$NEON_PROJECT_ID
```

`0.0.0-neonctl` is a prerelease of `0.0.0`, so it sorts below it: `users-sandbox.yaml`, which asks
for plain `neon-branch`, still gets the Neon API implementation, and
[`users-sandbox-neonctl.yaml`](users-sandbox-neonctl.yaml) pins `neon-branch@0.0.0-neonctl`. The plugin's
[`compare-timing.sh`](https://github.com/signadot/plugins/blob/main/neon/compare-timing.sh) reads the timing line from each
sandbox's create step:

```bash
$PLUGIN_DIR/compare-timing.sh compare-api compare-neonctl
```

```
SANDBOX                      RESOURCE     IMPLEMENTATION     TOTAL  INSTALL     NEON
compare-api                  usersDb      neon-api            2.9s     0.0s     2.9s
compare-neonctl              usersDb      neonctl            12.2s     8.3s     4.0s

neon-api: median create step   2.9s over 1 run(s)
neonctl:  median create step  12.2s over 1 run(s)

The Neon API implementation was 4.2x faster: 9.3s less per sandbox.
```

The neonctl implementation spent 8.3s installing `neonctl` from npm. Its calls to Neon took 4.0s,
against 2.9s for the Neon API implementation, which also waits for the branch's compute to start.
The two sandboxes were ready in 18s and 27s. Without arguments, `compare-timing.sh` reads every
sandbox that uses the plugin, so you can run it on your team's sandboxes too.

Delete the two sandboxes and the extra plugin version:

```bash
signadot sandbox delete compare-api
signadot sandbox delete compare-neonctl
signadot resourceplugin delete neon-branch@0.0.0-neonctl
```

## FAQ

### How do I give every pull request its own Neon database?

Create a Signadot sandbox for the pull request that requests the `neon-branch` plugin under
`resources`, and map `createbranch.connection-string` to the forked service's database setting,
as [`users-sandbox.yaml`](users-sandbox.yaml) does. In CI, also set the fork's image to the pull
request's image. Each sandbox gets its own Neon branch, and the branch is deleted with the
sandbox.

### Does a Neon branch copy the database?

No. A branch shares its parent's storage, copy-on-write, so it is ready in seconds whatever the
database's size, and it stores only the data the sandbox changes.

### Can a test in the sandbox change the shared database?

No. The forked service connects to its branch, and writes, deletes and schema migrations on a
branch never reach `main`. The baseline service keeps using `main`.

### What happens to the branch when the sandbox is deleted?

The plugin's delete step deletes it, including when the sandbox's `ttl` expires, so no branch is
left behind and you need no cleanup script.

### Does Neon need the sandbox's routing key?

No. Signadot routes requests for the sandbox to the forked `users-service`, and that service
connects to its branch through `DATABASE_URL`. The routing key never reaches Neon.

### How do I use this with my own service?

Install the plugin as its [README](https://github.com/signadot/plugins/tree/main/neon#installation)
describes, set the sandbox's `project-id` and `database-name` to your project and database, and
map the plugin's `createbranch.connection-string` output to the environment variable your
service reads its connection string from. If it reads `PGHOST` and friends instead, map
`createbranch.host` to `PGHOST`: a branch keeps the parent's roles and passwords.

## Clean up

```bash
signadot resourceplugin delete neon-branch
make clean
kubectl delete secret users-db-credentials
kubectl -n signadot delete secret neon-api-credentials
neonctl projects delete $NEON_PROJECT_ID
```

## Next steps

- [Neon branch plugin](https://github.com/signadot/plugins/tree/main/neon): the plugin's parameters, outputs, limitations and install steps for your own Neon project.
- [Neon Database Branching for Every Sandbox](https://www.signadot.com/docs/tutorials/neon-database-branching?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon): the full tutorial for this example.
- [Database tutorials](https://www.signadot.com/docs/tutorials/databases?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon): more ways to give each sandbox its own database, and to test schema changes.
- [Resource plugins](https://www.signadot.com/docs/reference/resource-plugins?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon): the spec that resource plugins follow.
- New to Signadot? [Create a free account](https://www.signadot.com/signup/?utm_source=github&utm_medium=readme&utm_campaign=examples&utm_content=neon) (no credit card), then try it on your own services.
- Questions? Ask in the [Signadot community Slack](https://join.slack.com/t/signadotcommunity/shared_invite/zt-1estxm8pv-qfiaNfiFFCaW~eUlXsVoEQ).
