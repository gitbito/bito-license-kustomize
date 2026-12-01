# Deploying the Bito License Server on Amazon EKS with Kustomize

## Overview

Install the Bito license server on Amazon EKS from its Kustomize package. You describe your environment in a Kustomize overlay, validate it on your workstation, apply it to the cluster in stages, then load your license. This guide covers release 1.0.1.

The license server hands your Bito license to your AI Architect and Code Review Agent installs and counts them against the license's install limit. Your installs call it over HTTPS; it never calls Bito, and it makes no AWS calls.

### What you deploy

| Workload | Kind | Role |
|----|----|----|
| `license-server` | Deployment and Service | The server, one replica. Service port 8405 answers `GET /health`, `POST /v1/licenses:fetch`, `POST /v1/installs:check` and `POST /v1/installs:release`, and 404 to every other path. |
| `license-server-mysql` | Deployment and Service | MySQL 8.4 (`mysql:8.4.13`) on a 5Gi volume, only when you choose the bundled database |
| `license-server-migrate-<release>` | Job | Creates and updates the database schema before the server starts (component `migrate-job`) |
| `license-server-preflight-<release>`, `license-server-post-check-<release>` | Job | Checks the Secrets and the database before the schema changes, and the server after the install (component `preflight`) |
| `license-server` | NetworkPolicy | Admits only your ingress controller to port 8405 |

The server's admin API listens on the pod's loopback address only. You use it with the `license-server` command inside the pod; no network path reaches it.

> [!IMPORTANT]
> The package creates no Ingress. Your own ingress controller or load balancer routes to Service `license-server`, port 8405, and terminates TLS ([Connect your ingress](#connect-your-ingress)).

### How the deployment works

1.  **The package** holds the server in `kustomize/base/` and a set of optional `kustomize/components/`. You never edit it.
2.  **Your overlay** is one `kustomization.yaml` in your own Git repository. It points at the package, lists the components you need, and holds your patches and two settings.
3.  **The validator** (`kustomize/validate/validate.sh`) checks the rendered overlay on your workstation. It never contacts a cluster.
4.  **The apply** (`scripts/kustomize-apply.sh`) runs in five stages, so the database and its schema exist before the server starts:

```
infra  →  pre  →  db  →  app  →  post
```

| Stage | What it applies |
|----|----|
| `infra` | The ConfigMaps, the NetworkPolicy, the External Secrets objects, the bundled MySQL and its volume claim |
| `pre` | The preflight Job (with `preflight`) |
| `db` | The migrate Job (with `migrate-job`) |
| `app` | The license server and its Service |
| `post` | The post-check Job (with `preflight`) |

5.  **The license.** Once the server runs, it prints an activation code. Bito turns it into a license key, which you load into the server ([Activate the license](#activate-the-license)).

### Installation at a glance

1.  [Check the prerequisites](#before-you-begin): your Bito workspace and API key, tools, cluster add-ons, AWS resources, and your own MySQL if you use one.
2.  [Download the package](#download-the-package).
3.  [Create your overlay](#create-the-overlay) from an example, with your workspace number.
4.  [Provide the two Secrets](#provide-secrets), with the hash of your Bito access key.
5.  [Set up the database](#set-up-the-database): bundled or your own MySQL.
6.  [Configure storage](#configure-storage) for the bundled MySQL on gp3.
7.  [Connect your ingress](#connect-your-ingress) and let it through the NetworkPolicy.
8.  [Validate the overlay](#validate-the-overlay).
9.  [Deploy](#deploy) with the staged apply script.
10. [Verify the deployment](#verify-the-deployment).
11. [Activate the license](#activate-the-license): request, validate and load the key.
12. [Point AI Architect at the server](#point-ai-architect-at-the-server).
13. [Point Code Review Agent at the server](#point-code-review-agent-at-the-server).

### Choose your options

Each choice maps to one component, or one patch, in your overlay. Decide these before you start.

| Decision | Options | Step |
|----|----|----|
| Secrets | AWS Secrets Manager through `external-secrets`, or two Secrets you create yourself | [Provide secrets](#provide-secrets) |
| Database | `bundled-mysql`, or your own MySQL 8.0 or 8.4 (Amazon RDS, Aurora MySQL 3), with `external-db` for TLS | [Set up the database](#set-up-the-database) |
| Storage | `storage-eks` (gp3) or the cluster's default class; only with the bundled MySQL | [Configure storage](#configure-storage) |
| Ingress | Your own Ingress, for an ingress controller (for example ingress-nginx) or the AWS Load Balancer Controller; or installs in the same cluster | [Connect your ingress](#connect-your-ingress) |
| Schema migrations | `migrate-job` (a Job before the server starts), or the server at start | [Set up the database](#set-up-the-database) |
| Recommended add-ons | `preflight` (checks before and after), `reloader` (restart on Secret change) | [Create the overlay](#create-the-overlay) |

> [!TIP]
> A typical EKS set-up: secrets in AWS Secrets Manager read with an IAM role (IRSA), the bundled MySQL on gp3, and your ingress-nginx controller in front. The overlay then lists `bundled-mysql`, `migrate-job`, `external-secrets`, `preflight`, `reloader` and `storage-eks`. [Complete overlay example](#complete-overlay-example) shows it.

<details>

<summary>Components that must not be combined</summary>

- `bundled-mysql` and `external-db`: one database only. The bundled MySQL's own certificate fails the host check. The validator refuses the pair (check V9).
- `external-secrets` and Secrets of the same names that you create yourself: one source per Secret. The apply script refuses both.
- `nginx`, `nginx-tls`, `ingress`, `byo-ingress-community-nginx`, `byo-ingress-f5-nginx`: these ship in the package but are not supported in this release. Leave them out.

</details>

<details>

<summary>Placeholders used in this guide</summary>

Replace every placeholder, angle brackets included. The namespace in every example is `bito-license`, and commands run from the root of the Git repository that holds `deploy/`.

| Placeholder | Meaning |
|----|----|
| `<VERSION>` | The package version, for example `1.0.1` |
| `<release>` | The version with dashes, for example `1-0-1`, as used in Job names |
| `<OLD_VERSION>` | The installed version, during an upgrade |
| `<ARCH>` | `amd64` or `arm64` |
| `<WORKSPACE_ID>` | Your Bito workspace number |
| `<ACCOUNT_ID>` | Your AWS account ID |
| `<REGION>` | The AWS Region of the cluster and the secret |
| `<CLUSTER>` | The EKS cluster name |
| `<OIDC_PROVIDER>` | The cluster's OIDC issuer without `https://` |
| `<SECRETS_READER_ROLE>` | The IAM role the External Secrets Operator uses to read the secret |
| `<SECRET_REF>` | Your Secrets Manager secret's name or full ARN, when it is not `license-server/platform` |
| `<INGRESS_NAMESPACE>` | The namespace of your ingress controller's pods |
| `<INSTALL_NAMESPACE>` | The namespace of an install in the same cluster that calls the server (AI Architect or Code Review Agent); one entry per namespace |
| `<YOUR_HOST>` | The host name your installs use to reach the server |
| `<TLS_SECRET>` | The TLS Secret with the certificate for `<YOUR_HOST>` |
| `<ACCESS_KEY>` | The Bito access key of an install, whose hash is in `access-key-hashes` |
| `<AI_ARCHITECT_NAMESPACE>` | The namespace of an AI Architect install made with its Kustomize package |
| `<CRA_HOST>` | The host name of your Code Review Agent install |
| `<CERTIFICATE_ARN>` | The ARN of the ACM certificate for `<YOUR_HOST>`, for an ALB |
| `<VPC_CIDR>` | The CIDR of the subnets an AWS load balancer runs in |
| `<DB_HOST>` | Your MySQL host name, as its TLS certificate names it (for Aurora, the cluster endpoint) |
| `<ACCESS_KEY_HASH>` | The hash `license-server hash-key` prints for your Bito access key |
| `<REGISTRY>` | Your container registry, for example `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com` |
| `<PULL_SECRET>` | The name of an image pull secret |
| `<STORAGE_CLASS>` | A block storage class that is not the cluster's default |
| `<PV_NAME>` | The PersistentVolume bound to the MySQL claim |

</details>

## Before you begin

Put these in place before the first apply. Each item comes from the component that needs it, so you only need the rows for the components you chose.

### Bito workspace and access key

| You need | Where to get it | Used for |
|----|----|----|
| A Bito workspace on `alpha.bito.ai`, and its workspace ID | Sign in to `alpha.bito.ai`. Find the workspace ID at <https://alpha.bito.ai/home/advance-settings>. | `LICENSE_SERVER_WORKSPACE_ID` and the activation code ([Create the overlay](#create-the-overlay)) |
| A Bito access (API) key | Generate an API key for this workspace at <https://alpha.bito.ai/home/advanced>. | Your installs send it with every request; the server keeps only its hash ([Provide secrets](#provide-secrets)) |

### Tools on your workstation

| Tool | Used for |
|----|----|
| `kubectl` 1.27 or newer | Building and applying the overlay, and running `license-server` in the pod. The examples in this guide were built with kubectl 1.35. |
| `yq` v4 (Mike Farah) | The validator. Other programs named `yq` are refused. Tested with v4.49. |
| `bash` | `scripts/kustomize-apply.sh` and `kustomize/validate/validate.sh` |
| `openssl` | The bundled MySQL's passwords |
| Docker (optional) | Hashing your Bito access key with the server's image, before the server runs. `sha256sum` (or `shasum -a 256`) works too ([Hash your Bito access key](#hash-your-bito-access-key)) |
| AWS CLI | The IAM role and the Secrets Manager secret |
| `curl`, `tar` | Downloading and unpacking the package |

### Cluster add-ons and AWS resources

The package states no minimum Kubernetes version. It uses the namespace label `kubernetes.io/metadata.name` (Kubernetes 1.22 and newer) and, when you label the namespace for Pod Security, Pod Security admission (1.25 and newer).

| Needed when you use | Install or create | If it is missing |
|----|----|----|
| Every install | The namespace (the package has no Namespace object) | The apply script refuses to start. |
| Every install | NetworkPolicy enforcement: the VPC CNI's network policy agent (`enableNetworkPolicy`) or another CNI such as Calico | The package's NetworkPolicy is ignored, and any pod in the cluster can reach port 8405. |
| Every install | Your ingress controller or load balancer, with a host name and a TLS certificate | Your AI Architect installs cannot reach the server. |
| `external-secrets` | The External Secrets Operator **0.16.0 or later**, already installed in the cluster by you. It is a cluster prerequisite, not an AWS add-on, and this package does not install it ([External Secrets Operator: Getting started](https://external-secrets.io/latest/introduction/getting-started/)). | The apply script refuses: the operator's CRDs are missing. |
| `external-secrets` with IRSA | An IAM OIDC provider for the cluster | The SecretStore never becomes ready; neither Secret is created. |
| `external-secrets` with IRSA, on a private cluster | Interface VPC endpoints for Secrets Manager (`com.amazonaws.<REGION>.secretsmanager`) and STS (`com.amazonaws.<REGION>.sts`) | The SecretStore never becomes ready; neither Secret is created. |
| `external-secrets` with EKS Pod Identity | The EKS Pod Identity Agent add-on | The operator gets no role. |
| `reloader` | Stakater Reloader, watching the namespace | A Secret change restarts nothing. |
| `bundled-mysql` with `storage-eks` | The Amazon EBS CSI driver and a storage class `gp3` | MySQL's claim stays `Pending`. |
| `bundled-mysql` without `storage-eks` | A default storage class with `ReadWriteOnce` block storage. Never NFS. | MySQL's claim stays `Pending`. |
| Your own MySQL | MySQL 8.0 or 8.4 (for example Amazon RDS or Aurora MySQL 3), already running and reachable from the cluster, with the database and accounts of `kustomize/docs/database-grants.sql`. It is your prerequisite: this package does not create it ([Set up the database](#set-up-the-database)). | The preflight or the server stops with what to fix. |
| A private registry | The package's two images copied to it, tags kept | Pods cannot pull. |

### Network access

- Into the server: only your ingress controller's pods, or your load balancer's subnets, on port 8405. The package's NetworkPolicy admits nothing else ([Connect your ingress](#connect-your-ingress)).
- From the server: only to MySQL. It never calls Bito or AWS.
- From the External Secrets Operator: HTTPS to AWS STS and Secrets Manager.
- From your AI Architect installs: HTTPS to `<YOUR_HOST>`.

### Pod Security

If your policy labels namespaces for Pod Security, the level depends on the database:

| Database | Level | Why |
|----|----|----|
| Your own MySQL | `restricted` | Every pod of the package passes it. The server runs as uid 10001. |
| Bundled MySQL | `baseline` | The bundled MySQL starts as root, with only the capabilities it needs, so it does not pass `restricted`. |

## Download the package

Bito publishes one package per release and node architecture on the [GitHub releases page](https://github.com/gitbito/bito-license-kustomize/releases).

### Download

Bito tells you the version. Pick the file for your nodes' architecture; the `amd64` and `arm64` files of a release are identical apart from the name, and the images are multi-architecture.

```bash
kubectl get nodes -L kubernetes.io/arch
```

```bash
curl -fLO https://github.com/gitbito/bito-license-kustomize/releases/download/<VERSION>/bito-license-server-<VERSION>-<ARCH>.tar.gz
```

### Unpack next to your overlay

Keep the package unchanged in your Git repository, next to your overlay. An upgrade then adds one folder and changes one path.

```bash
mkdir -p deploy && tar -xzf bito-license-server-<VERSION>-<ARCH>.tar.gz -C deploy
rm bito-license-server-<VERSION>-<ARCH>.tar.gz
```

```
deploy/
├── bito-license-server-<VERSION>-<ARCH>/   # the package, never edited
└── overlays/
    └── prod/
        └── kustomization.yaml               # your overlay (next step)
```

<details>

<summary>What is in the package</summary>

| Path | Contents |
|----|----|
| `kustomize/base/` | The server: `infra/` (ConfigMap `license-server-config`, NetworkPolicy), `app/` (Deployment and Service), and the empty stages `db/` and `post/` |
| `kustomize/components/` | The optional pieces, each with a `README.md` |
| `kustomize/examples/overlays/bundled-db/`, `external-db/` | The two starting points for your overlay, each with a README |
| `kustomize/validate/` | `validate.sh` and its README |
| `kustomize/contract.yaml` | The setting keys, Secret keys, images and credential rule of this release; read by the validator |
| `kustomize/docs/database-grants.sql` | The database, accounts and grants for your own MySQL |
| `scripts/kustomize-apply.sh` | The staged apply |
| `docs/` | `install-kustomize.md`, `upgrade.md`, `backup-restore.md`, `byo-proxy.md`, `troubleshooting.md` |
| `helm/license-server/` | The Helm chart the package is rendered from; not used by this guide |
| `VERSION` | The release |

Every object carries the labels `license-server.bito.ai/stage` (`infra`, `pre`, `db`, `app`, `post`) and `app.kubernetes.io/version`. Job names end in the release, for example `license-server-migrate-1-0-1`.

</details>

## Create the overlay

The overlay is the only file you edit. It points at the package, lists your components, holds two settings, and collects the patches from the following steps.

### Copy an example overlay

Start from `bundled-db` for the bundled MySQL, or from `external-db` for your own MySQL:

```bash
mkdir -p deploy/overlays/prod
cp deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/examples/overlays/bundled-db/kustomization.yaml deploy/overlays/prod/
```

Then edit the copy:

1.  Change every `../../../` prefix to `../../bito-license-server-<VERSION>-<ARCH>/kustomize/`. The examples build from inside the package; your copy builds from `deploy/overlays/prod`.
2.  Keep `namespace: bito-license`, or set your namespace.
3.  Do not set `namePrefix` or `nameSuffix`. The Secrets, Jobs and checks use the package's names.

### Set the two settings

The settings go under `literals:` of the `configMapGenerator` entry `license-server-config`, as `KEY=value` lines. The example ships the workspace as `CHANGE_ME`, which the validator and the apply script refuse.

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: license-server-config
    behavior: merge
    literals:
      - LICENSE_SERVER_ENV=production
      - LICENSE_SERVER_WORKSPACE_ID=<WORKSPACE_ID>
```

| Key | Value |
|----|----|
| `LICENSE_SERVER_ENV` | The key set the server trusts: `production`, unless Bito says otherwise. A license key signed for another environment is refused. |
| `LICENSE_SERVER_WORKSPACE_ID` | Your Bito workspace number. `license-server request` puts it into the activation code. |

### List your components

Keep this order and remove the lines you do not use.

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
resources:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/base

components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/bundled-mysql     # bundled database only; before storage-eks
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/migrate-job
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/external-db       # your MySQL with TLS only; after migrate-job
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/external-secrets
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/preflight
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/reloader
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/storage-eks       # bundled database only
```

> [!NOTE]
> A component patches only what the base and the components listed before it contain. That is why `bundled-mysql` comes before `storage-eks`, and `migrate-job` before `external-db`.

### Where your changes go

| Change | Where in the overlay | Guide |
|----|----|----|
| Workspace number, key set | `configMapGenerator` entry `license-server-config` | [Configuration settings](#configuration-settings) |
| Ingress controller namespace, role ARN, Region, CPU and memory, volume size | `patches:` | The following steps give each patch. |
| Your database's CA bundle | `configMapGenerator` entry `license-server-db-ca` | [Set up the database](#set-up-the-database) |
| Image registry | `images:` | [Container images](#container-images) |
| Credentials, access-key hashes, the license key | Never in the overlay | [Provide secrets](#provide-secrets) |

A kustomization holds each key once. If your overlay already has `patches:` or `configMapGenerator:`, add the entries of the following steps to that list. A finished overlay is shown in [Complete overlay example](#complete-overlay-example).

## Provide secrets

The server reads two Kubernetes Secrets with fixed names, `license-server-db` and `license-server-license`. The package holds no Secret, and your overlay must hold none either. Pick the setup that matches your environment and add its block to your overlay's `kustomization.yaml`.

### Hash your Bito access key

Your AI Architect installs send their Bito access key with every request. The server keeps only its SHA-256 hash, in `access-key-hashes`. Hash the key with the server's image, on any host with Docker. It asks for the key without echoing it, and prints only the hash:

```bash
docker run --rm -it docker.io/bitoai/license-server:<VERSION> hash-key
```

```
Bito access key (input hidden):
<ACCESS_KEY_HASH>
```

Without Docker, hash the key with `sha256sum` (on macOS, `shasum -a 256`). Paste the key without a `Bearer ` prefix and press Enter. The key is not echoed, and `printf '%s'` adds no newline, so the hash is the one the server computes:

```bash
read -rs KEY && printf '%s' "$KEY" | sha256sum | cut -d' ' -f1; unset KEY
```

The hash is 64 lowercase hex characters. Several keys are allowed: separate their hashes with commas.

The hash goes into `access-key-hashes`: the property of that name in your AWS Secrets Manager secret, or the key of that name in the Secret `license-server-license` you create. Keep it ready: you need it when you create the secret below.

### Choose your setup

| Your environment | Setup |
|----|----|
| The values live in AWS Secrets Manager. The cluster has an IAM OIDC provider, and the operator reads the secret with an IAM role (IRSA). | **Secrets Manager with IRSA** |
| The values live in AWS Secrets Manager. The cluster uses EKS Pod Identity, or allows no public OIDC endpoint. | **Secrets Manager with Pod Identity** |
| You create the two Secrets yourself, with `kubectl` or your own tooling. | **Create the Secrets yourself** |

Each Secret comes from one source, never both. The apply script refuses a Secret in the overlay, a Secret that is missing, and a Secret made both ways.

### Add it to your overlay

#### Secrets Manager with IRSA

> [!NOTE]
> The AWS Secrets Manager setups need the External Secrets Operator, 0.16.0 or later, already installed in your cluster. It is a cluster prerequisite, not an AWS add-on, and this package does not install it. Install it first: [External Secrets Operator: Getting started](https://external-secrets.io/latest/introduction/getting-started/).

Component `external-secrets` reads one secret, `license-server/platform`, with an IAM role, and writes both Secrets. It refreshes them every hour.

**You need:** the External Secrets Operator in the cluster, your access-key hash, and an IAM role (IRSA) that the operator uses to read the secret. Create the secret first; then put the role's ARN and the secret's Region into your overlay, where both ship as `CHANGE_ME`.

> [!TIP]
> The secret's name is your choice. The package reads `license-server/platform`; if you name it otherwise, update the matching `remoteRef` keys in your overlay (the `replacements` block below), and name your secret in the role's permission policy.

##### 1. Create the secret

One JSON document with one property per key, written to a private temporary folder outside your Git repository (`$TMP`) and deleted once the secret exists. Every mapped property must exist, even when its value is empty: a missing property fails the whole ExternalSecret. Write it outside Git. For the bundled MySQL, generate the two passwords, with your access-key hash:

```bash
umask 077
TMP=$(mktemp -d)
printf '{"mysql-host":"license-server-mysql","mysql-port":"3306","mysql-database":"license_server","mysql-user":"license_server","mysql-password":"%s","mysql-root-password":"%s","access-key-hashes":"%s","license-key":""}\n' "$(openssl rand -base64 24)" "$(openssl rand -base64 24)" '<ACCESS_KEY_HASH>' > "$TMP/platform.json"
```

You can use your own values instead: set `mysql-user` (not `root`), `mysql-password` and `mysql-root-password` to yours, in place of `license_server` and the two `$(openssl rand -base64 24)`. Keep `mysql-host` and `mysql-port` as shown, and use no `"` or `\` in a value.

For your own MySQL, write your host, port, database, account and password instead, and the optional keys you map ([Set up the database](#set-up-the-database)). Then create the secret and delete the file:

```bash
aws secretsmanager create-secret --region <REGION> --name license-server/platform --secret-string "file://$TMP/platform.json"
rm -rf "$TMP"
```

`license-key` stays empty until Bito sends the key ([Activate the license](#activate-the-license)). With the bundled MySQL, the passwords are read only on MySQL's first start; keep them in the secret unchanged.

##### 2. Create the IAM role

1.  Find the cluster's OIDC issuer. If the cluster has no IAM OIDC provider yet, create one for it.

```bash
aws eks describe-cluster --name <CLUSTER> --region <REGION> --query "cluster.identity.oidc.issuer" --output text
```

2.  Create `<SECRETS_READER_ROLE>` with this trust policy. The subject names the namespace and the ServiceAccount `license-server-external-secrets` exactly.

*File:* `trust-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "<OIDC_PROVIDER>:sub": "system:serviceaccount:bito-license:license-server-external-secrets",
      "<OIDC_PROVIDER>:aud": "sts.amazonaws.com"
    } }
  }]
}
```

3.  Attach this permission policy. If the secret uses a customer-managed KMS key, also allow `kms:Decrypt` on that key.

*File:* `permission-policy.json`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:license-server/platform-*"
  }]
}
```

Only the operator needs a role. The license server's pods mount no ServiceAccount token and make no AWS calls.

##### 3. Add to your overlay

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/external-secrets

patches:
  # The IAM role the operator assumes to read the secret
  - target: {kind: ServiceAccount, name: license-server-external-secrets}
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>
  # The Region of the secret
  - target: {group: external-secrets.io, kind: SecretStore, name: license-server-secrets-store}
    patch: |-
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>
```

##### With the bundled MySQL, also add

Only when `bundled-mysql` is in `components:`. It maps the root password, which the component does not map by default. Without it MySQL stays in `CreateContainerConfigError`.

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target: {group: external-secrets.io, kind: ExternalSecret, name: license-server-db}
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-root-password
          remoteRef:
            key: license-server/platform
            property: mysql-root-password
```

For your own MySQL, map the optional keys you use the same way ([Set up the database](#set-up-the-database)).

##### Check the build

```bash
kubectl kustomize deploy/overlays/prod | grep -n 'CHANGE_ME'
```

No output means the role and the Region are set (with the workspace and the ingress namespace of the other steps).

<details>

<summary>A secret with another name, or referenced by ARN</summary>

Every entry of the two ExternalSecrets reads `license-server/platform`. To read `<SECRET_REF>` instead, add this to your overlay. The `replacements` block writes it into `remoteRef.key` of every entry, including the ones your own patches add.

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: license-server-secret-ref
    literals:
      - key=<SECRET_REF>
    options:
      disableNameSuffixHash: true
      annotations:
        config.kubernetes.io/local-config: "true"  # build only, never applied

replacements:
  - source:
      kind: ConfigMap
      name: license-server-secret-ref
      fieldPath: data.key
    targets:
      - select:
          group: external-secrets.io
          kind: ExternalSecret
        fieldPaths:
          - spec.data.*.remoteRef.key
```

Add the generator entry to your existing `configMapGenerator:` list, next to `license-server-config`; a second `configMapGenerator:` key replaces the first. Then check that no entry still reads the default name, and give the role's permission policy your secret's ARN:

```bash
kubectl kustomize deploy/overlays/prod | grep -c 'key: license-server/platform'
```

It prints `0`.

</details>

<details>

<summary>If the SecretStore is not ready</summary>

Without the role, its trust policy or a network path to AWS, the SecretStore never becomes ready, neither Secret is created, and the apply script stops at the wait after stage `infra`. Check:

- The role ARN on ServiceAccount `license-server-external-secrets`.
- The subject in the trust policy names namespace `bito-license` and ServiceAccount `license-server-external-secrets` exactly.
- The SecretStore's Region is the secret's Region.

```bash
kubectl -n bito-license describe secretstore license-server-secrets-store
kubectl -n bito-license describe externalsecret license-server-db
```

</details>

**OR**

#### Secrets Manager with Pod Identity

Component `external-secrets`, without the per-store sign-in. The operator signs in with its own pod's credentials: an EKS Pod Identity association on the operator's own ServiceAccount.

**You need:** the secret's Region, and a role associated with the operator's ServiceAccount that may read the secret.

##### 1. Create the secret and the role

Create the secret as in the IRSA section, and associate an IAM role that may read it with the operator's ServiceAccount, in the operator's namespace, with the EKS Pod Identity Agent installed.

##### 2. Add to your overlay

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/external-secrets

patches:
  # The operator signs in with its own credentials
  - target: {group: external-secrets.io, kind: SecretStore, name: license-server-secrets-store}
    patch: |-
      - op: remove
        path: /spec/provider/aws/auth
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>
  # The ServiceAccount's role is unused
  - target: {kind: ServiceAccount, name: license-server-external-secrets}
    patch: |-
      - op: remove
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
```

With the bundled MySQL, also add the `mysql-root-password` patch of the IRSA section.

> [!IMPORTANT]
> The operator's own credentials then serve every SecretStore without an `auth` block in the cluster, not only this namespace's. Limit the role's permission policy to this secret.

##### Check the build

```bash
kubectl kustomize deploy/overlays/prod | grep -nE 'CHANGE_ME|serviceAccountRef'
```

No output means the Region is set and the store has no per-store sign-in.

**OR**

#### Create the Secrets yourself

No component. You create both Secrets in the namespace with `kubectl` or your own tooling, before the first apply.

##### Add to your overlay

Nothing. Leave `external-secrets` out of `components:`.

> [!IMPORTANT]
> Do not put a Secret, or a `secretGenerator`, into the overlay. The validator fails any Secret object that carries data (check V6), and the apply script refuses it.

##### Before the first apply

Create the namespace first ([Deploy](#deploy)). Write two env files outside Git and outside the package folder, create the Secrets from them, and delete the files. For the bundled MySQL, generate the two passwords:

```bash
umask 077
TMP=$(mktemp -d)
printf 'mysql-host=license-server-mysql\nmysql-port=3306\nmysql-database=license_server\nmysql-user=license_server\nmysql-password=%s\nmysql-root-password=%s\n' "$(openssl rand -base64 24)" "$(openssl rand -base64 24)" > "$TMP/db.env"
printf 'access-key-hashes=%s\nlicense-key=\n' '<ACCESS_KEY_HASH>' > "$TMP/license.env"
kubectl -n bito-license create secret generic license-server-db --from-env-file="$TMP/db.env"
kubectl -n bito-license create secret generic license-server-license --from-env-file="$TMP/license.env"
rm -rf "$TMP"
```

You can use your own values instead: set `mysql-user` (not `root`), `mysql-password` and `mysql-root-password` to yours, in place of `license_server` and the two `$(openssl rand -base64 24)`, each on one line. For your own MySQL, write `db.env` with your values instead ([Set up the database](#set-up-the-database)).

> [!WARNING]
> With the bundled MySQL, **keep the two passwords**: back up the Secret ([Back up and restore](#back-up-and-restore)). MySQL takes them on the first start of its volume; changing them in the Secret later does not change MySQL. Deleting the namespace deletes these Secrets.

### Reference

<details>

<summary>Secret keys</summary>

<table>
<thead>
<tr>
<th>Secret</th>
<th>Key</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="5"><code>license-server-db</code></td>
<td><code>mysql-host</code>, <code>mysql-port</code></td>
<td>Database host and port. Bundled MySQL: <code>license-server-mysql</code>, <code>3306</code>.</td>
</tr>
<tr>
<td><code>mysql-database</code></td>
<td>The database, for example <code>license_server</code>.</td>
</tr>
<tr>
<td><code>mysql-user</code>, <code>mysql-password</code></td>
<td>The application account.</td>
</tr>
<tr>
<td><code>mysql-root-password</code></td>
<td>Only with the bundled MySQL.</td>
</tr>
<tr>
<td><code>mysql-tls</code>, <code>mysql-migrate-user</code>, <code>mysql-migrate-password</code></td>
<td>Optional. <code>mysql-tls</code> is <code>false</code>, <code>true</code>, <code>skip-verify</code> or <code>preferred</code>; <code>true</code> with <code>external-db</code>. The migration account is used by the migrate Job.</td>
</tr>
<tr>
<td rowspan="2"><code>license-server-license</code></td>
<td><code>access-key-hashes</code></td>
<td>The SHA-256 of each Bito access key your installs send, comma-separated, as <code>license-server hash-key</code> prints it. The server reads it as <code>LICENSE_SERVER_ACCESS_KEY_HASHES</code>.</td>
</tr>
<tr>
<td><code>license-key</code></td>
<td>Empty until Bito sends the license key. The server reads it as <code>LICENSE_SERVER_LICENSE_KEY</code>.</td>
</tr>
</tbody>
</table>

No value may hold a line break; a trailing newline counts. The preflight refuses it (check P2).

</details>

<details>

<summary>Role ARN and secret ARN</summary>

|  | Role ARN | Secret ARN |
|----|----|----|
| Identifies | **Who** reads the secret: the IAM role the operator assumes | **What** is read: the Secrets Manager secret |
| Example | `arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>` | `arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:license-server/platform-AbC123` |
| Set in | The annotation `eks.amazonaws.com/role-arn` of ServiceAccount `license-server-external-secrets` | `remoteRef.key` of the two ExternalSecrets; by name, unless you use the `replacements` block |

</details>

## Set up the database

The database holds the server's identity and its installs. Use the bundled MySQL, or your own MySQL 8.0 or 8.4. Pick the setup that matches your environment and add its block to your overlay's `kustomization.yaml`.

> [!NOTE]
> Your own MySQL must already exist before the first apply: a MySQL 8.0 or 8.4 server the cluster's pods reach, with the database and accounts of `kustomize/docs/database-grants.sql` (see "Prepare the database" below). It is your prerequisite: this package creates only the bundled MySQL.

> [!WARNING]
> The server's identity, its install ID, lives in this database. Lose the database and you have a new server: Bito must retire the old one, and you activate the license again. Back it up ([Back up and restore](#back-up-and-restore)).

### Choose your setup

| Your environment | Setup |
|----|----|
| No database of your own. MySQL runs in the namespace. | **Bundled MySQL** |
| Your own MySQL 8.0 or 8.4, such as Amazon RDS or Aurora MySQL 3, reached over TLS with its CA bundle. Recommended for any database outside the cluster. | **Your MySQL with TLS** |
| Your own MySQL, without certificate checks. | **Your MySQL without TLS** |

### Add it to your overlay

#### Bundled MySQL

Component `bundled-mysql` runs MySQL 8.4 in the namespace as `license-server-mysql` on port 3306, with a 5Gi `ReadWriteOnce` claim and a 256 MiB buffer pool. MySQL creates the database and the account on the first start of an empty volume.

**You need:** a storage class for the claim: `gp3` through `storage-eks` ([Configure storage](#configure-storage)), or the cluster's default.

##### Add to your overlay

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/bundled-mysql   # before storage-eks
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/migrate-job
```

In `license-server-db`: `mysql-host` is `license-server-mysql`, `mysql-port` is `3306`, and `mysql-root-password` is set. With AWS Secrets Manager, add the `mysql-root-password` patch ([Provide secrets](#provide-secrets)). The migrate Job signs in as `mysql-user`, which owns its database.

<details>

<summary>Do not combine with</summary>

`external-db`. The validator refuses the combination (check V9).

</details>

**OR**

#### Your MySQL with TLS

Component `external-db` makes the server and the migrate Job trust only your CA bundle, and check that the database's certificate is issued for `mysql-host`. TLS 1.2 or newer is required.

**You need:** the database's CA bundle, and its host name as the certificate names it, `<DB_HOST>`. An IP address or another alias fails the check.

##### Add to your overlay

Save the bundle beside your `kustomization.yaml`. For Amazon RDS and Aurora, take your Region's bundle:

```bash
curl -fsSL -o deploy/overlays/prod/db-ca.pem https://truststore.pki.rds.amazonaws.com/<REGION>/<REGION>-bundle.pem
```

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/migrate-job
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/external-db   # after migrate-job

configMapGenerator:
  # Your CA bundle; keep the stage label and no name hash
  - name: license-server-db-ca
    files:
      - ca.pem=db-ca.pem
    options:
      disableNameSuffixHash: true
      labels:
        license-server.bito.ai/stage: infra
```

Add the entry to your `configMapGenerator:` list, next to `license-server-config`. In `license-server-db`, set `mysql-host` to `<DB_HOST>` and `mysql-tls` to `true`. With AWS Secrets Manager, map the optional keys you use:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target: {group: external-secrets.io, kind: ExternalSecret, name: license-server-db}
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-tls
          remoteRef:
            key: license-server/platform
            property: mysql-tls
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-migrate-user
          remoteRef:
            key: license-server/platform
            property: mysql-migrate-user
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-migrate-password
          remoteRef:
            key: license-server/platform
            property: mysql-migrate-password
```

Keep only the entries you use. Each mapped property must exist in the secret.

##### Check the build

```bash
kubectl kustomize deploy/overlays/prod | grep -c 'value: /etc/license-server/db-ca/ca.pem'
```

It prints `2`: `DB_CA_FILE` is set on the server and on the migrate Job.

<details>

<summary>Prepare the database</summary>

`kustomize/docs/database-grants.sql` creates the database `license_server`, the application account (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) and the migration account (the same, plus `CREATE`, `ALTER`, `INDEX`). Copy it outside Git, replace each `<placeholder>` as its comments say, run it once as an administrator, and delete the copy (it holds passwords):

```bash
cp deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/docs/database-grants.sql my-grants.sql
mysql -h <DB_HOST> -u admin -p < my-grants.sql
rm my-grants.sql
```

Without a migration account (`mysql-migrate-user` empty), the application account migrates the schema and needs `CREATE`, `ALTER` and `INDEX` too. Aurora's `require_secure_transport` may stay on.

</details>

<details>

<summary>Rotate the CA bundle</summary>

Replace `db-ca.pem`, apply stage `infra`, and restart the server. The migrate Job reads the new bundle at the next release.

```bash
kubectl -n bito-license apply -k deploy/overlays/prod -l license-server.bito.ai/stage=infra
kubectl -n bito-license rollout restart deployment/license-server
```

</details>

<details>

<summary>Do not combine with</summary>

`bundled-mysql`. The validator refuses the combination (check V9).

</details>

**OR**

#### Your MySQL without TLS

No database component. The server connects to your MySQL as `license-server-db` says.

**You need:** the database and accounts of `kustomize/docs/database-grants.sql` (see the TLS section), and a network path from the pods to the database.

##### Add to your overlay

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/migrate-job
```

In `license-server-db`, set your host, port, database, account and password. `mysql-tls` may be `false`, `skip-verify` or `preferred`; with AWS Secrets Manager, map it and the migration account as the TLS section shows.

> [!IMPORTANT]
> The access-key hashes are not in the database, but the server's identity and its installs are. For a database outside the cluster, prefer the TLS setup.

### Reference

<details>

<summary>How the schema is created</summary>

With `migrate-job`, the Job `license-server-migrate-<release>` runs `license-server migrate` in stage `db`, as the migration account when one is set. The component sets `DB_MIGRATE_ON_START=false`, so the server only checks that the schema is current and refuses to start while it is behind. Each release runs its own Job once.

Without `migrate-job`, the server migrates at start as the application account, which then needs `CREATE`, `ALTER` and `INDEX`.

</details>

## Configure storage

Only the bundled MySQL needs storage: one 5Gi `ReadWriteOnce` claim on block storage. The license server itself has no volumes, and nothing needs EFS. Skip this step with your own MySQL.

> [!WARNING]
> Choose before the first apply. A claim's storage class and access modes cannot change later; adding or removing `storage-eks` on a running install makes `kubectl apply` fail on the claim.

### Choose your setup

| Your environment | Setup |
|----|----|
| The Amazon EBS CSI driver and a storage class named `gp3`. | **gp3** |
| A default storage class with block storage that you want to use. | **Default storage class** |

### Add it to your overlay

#### gp3

Component `storage-eks` sets `storageClassName: gp3` and `ReadWriteOnce` on the claim `license-server-mysql`.

**You need:** the EBS CSI driver (`ebs.csi.aws.com`) and a storage class named `gp3` in the cluster.

##### Add to your overlay

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/storage-eks   # after bundled-mysql
```

List `storage-eks` after `bundled-mysql`; listed before, the claim keeps no class and the cluster's default is used.

##### Check the build

```bash
kubectl kustomize deploy/overlays/prod | grep -n 'storageClassName'
```

It prints `storageClassName: gp3`.

<details>

<summary>Create the storage class</summary>

The package does not create it. Check first, then apply once per cluster if it is missing:

```bash
kubectl get storageclass
```

*File:* `storageclass-gp3.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

```bash
kubectl apply -f storageclass-gp3.yaml
```

`WaitForFirstConsumer` creates the EBS volume in the zone where the MySQL pod is scheduled. The class sets no `reclaimPolicy`, so `Delete` applies: deleting the claim deletes its EBS volume and the data on it. Add `reclaimPolicy: Retain` to keep the volume. `allowVolumeExpansion: true` lets the claim grow later.

</details>

**OR**

#### Default storage class

No component. The claim names no class, so the cluster's default class applies.

**You need:** one storage class marked `(default)` in `kubectl get storageclass`, giving `ReadWriteOnce` block storage, for example an EBS `gp3` class. Never NFS for MySQL data.

##### Add to your overlay

Nothing. To use another class that is not the default, name it on the claim:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target: {kind: PersistentVolumeClaim, name: license-server-mysql}
    patch: |-
      - op: add
        path: /spec/storageClassName
        value: <STORAGE_CLASS>
```

On a cluster with no default class, the claim stays `Pending`, and the apply script stops at the MySQL rollout wait after stage `infra`.

Check the class's `RECLAIMPOLICY` in `kubectl get storageclass`. With `Retain`, deleting the claim or the namespace leaves the EBS volume behind ([Day-2 operations](#day-2-operations), "Uninstall").

## Connect your ingress

Your own ingress controller or load balancer exposes the server, and terminates TLS. The package's NetworkPolicy admits only the source your overlay names, so this step has two parts: route to the server, and let your ingress through.

Route these paths, or the whole host, to Service `license-server`, port 8405, in namespace `bito-license`: `GET /health`, `POST /v1/licenses:fetch`, `POST /v1/installs:check` and `POST /v1/installs:release`. Pass the `Authorization` header through unchanged. The server answers 404 to every other path, refuses request bodies over 64 KiB (413), and times requests out (503), so your ingress needs no rules of its own for that.

### Choose your setup

| Your environment | Setup |
|----|----|
| Installs reach the server through an Ingress: an ingress controller in the cluster, such as the community ingress-nginx controller, or the AWS Load Balancer Controller, which creates an ALB. | **Your own Ingress** |
| Your installs run in the same cluster and call the Service directly, with no ingress. | **Installs in the same cluster** |

### Add it to your overlay

#### Your own Ingress

The package creates no Ingress, so you write your own. It holds what your controller needs: the ingress class, the controller's annotations, the host (with a DNS record for it), and the TLS Secret or certificate.

**You need:** your host name, `<YOUR_HOST>`, and a certificate for it: a TLS Secret, `<TLS_SECRET>`, for an ingress controller, or an ACM certificate, `<CERTIFICATE_ARN>`, for an ALB.

##### 1. Write the Ingress

**ingress-nginx.** TLS ends at the controller, with the Secret `<TLS_SECRET>` in namespace `bito-license`.

*File:* `deploy/overlays/prod/ingress-license-server.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: license-server
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - <YOUR_HOST>
      secretName: <TLS_SECRET>
  rules:
    - host: <YOUR_HOST>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: license-server
                port:
                  number: 8405
```

**AWS Load Balancer Controller.** The controller creates an ALB for this Ingress. TLS ends at the ALB, with your ACM certificate. With `target-type: ip` the ALB sends traffic straight to the pod, and it checks the pod's `/health`.

*File:* `deploy/overlays/prod/ingress-license-server.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: license-server
  annotations:
    alb.ingress.kubernetes.io/scheme: internal
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: <CERTIFICATE_ARN>
    alb.ingress.kubernetes.io/healthcheck-path: /health
spec:
  ingressClassName: alb
  rules:
    - host: <YOUR_HOST>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: license-server
                port:
                  number: 8405
```

With a certificate ARN the ALB listens on HTTPS 443. Once the controller has created the ALB, `kubectl -n bito-license get ingress license-server` shows its address; point the DNS record for `<YOUR_HOST>` at it.

##### 2. Add it to your overlay

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
resources:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/base
  - ingress-license-server.yaml
```

An object you add without the label `license-server.bito.ai/stage` is yours: the validator does not judge it, and the apply script applies it with the last, whole-overlay apply. Do not give it the package's labels.

##### 3. Let your ingress through the NetworkPolicy

The NetworkPolicy admits the pods of your controller's namespace. The example ships it as `CHANGE_ME`, which the validator and the apply script refuse.

**You need:** your controller's namespace, `<INGRESS_NAMESPACE>`, and optionally its pods' labels.

```bash
kubectl get pods -A --show-labels | grep -i ingress
```

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  # The one setting for your ingress: the namespace of your ingress controller
  - target: {kind: NetworkPolicy, name: license-server}
    patch: |-
      - op: replace
        path: /spec/ingress/0/from
        value:
          - namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: <INGRESS_NAMESPACE>
```

To admit only the controller's pods in that namespace, add their labels in the same entry:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
          - namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: <INGRESS_NAMESPACE>
            podSelector:
              matchLabels:
                app.kubernetes.io/name: ingress-nginx
```

<details>

<summary>Optional: only for an ALB or NLB with target-type ip</summary>

A load balancer with `target-type: ip` reaches the pod from its own addresses in your VPC subnets, not from an ingress controller's pods, so a namespace admits none of it. Admit the subnets with an `ipBlock` instead, with the CIDR of the subnets the load balancer runs in, `<VPC_CIDR>`:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target: {kind: NetworkPolicy, name: license-server}
    patch: |-
      - op: replace
        path: /spec/ingress/0/from
        value:
          - ipBlock:
              cidr: <VPC_CIDR>
```

The patch replaces the whole list: to admit an ingress controller as well, keep its `namespaceSelector` entry beside the `ipBlock`. With an NLB that keeps the client's IP address, the traffic comes from your installs' addresses: admit their CIDR instead.

</details>

##### Check the build

```bash
kubectl kustomize deploy/overlays/prod | grep -nE 'kubernetes.io/metadata.name|cidr:'
```

It shows your controller's namespace or your CIDR, not `CHANGE_ME`.

<details>

<summary>Controller, DNS and certificate</summary>

1.  Your ingress controller and its IngressClass, or the AWS Load Balancer Controller.
2.  A DNS record for `<YOUR_HOST>` that points at the controller's load balancer, or at the ALB.
3.  The TLS Secret `<TLS_SECRET>` in namespace `bito-license`, with a certificate for your host (for example from cert-manager), or, for an ALB, the ACM certificate `<CERTIFICATE_ARN>`. The package creates neither.

</details>

> [!NOTE]
> A proxy outside the cluster cannot reach the Service. Route it through an ingress controller or a load balancer in the cluster.

**OR**

#### Installs in the same cluster

The NetworkPolicy admits the namespace of each install that calls the server, AI Architect or Code Review Agent, and the install calls the Service by its cluster name. Nothing leaves the cluster, and no ingress, DNS record or certificate is involved.

**You need:** the namespace of each install that calls the server, `<INSTALL_NAMESPACE>`.

##### Add to your overlay

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target: {kind: NetworkPolicy, name: license-server}
    patch: |-
      - op: replace
        path: /spec/ingress/0/from
        value:
          # one entry per namespace of an install that calls the server
          - namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: <INSTALL_NAMESPACE>
```

The server's URL for those installs is `http://license-server.bito-license.svc.cluster.local:8405`. Add one `namespaceSelector` entry per namespace, and keep your ingress controller's entry if other installs come through it.

### Check from outside

After the deploy, through your ingress: `/health` answers 200, an admin path answers 404, and a fetch without the access key answers 401.

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<YOUR_HOST>/health
curl -s -o /dev/null -w '%{http_code}\n' https://<YOUR_HOST>/v1/activation-code
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://<YOUR_HOST>/v1/licenses:fetch
```

```
200
404
401
```

A timeout means the NetworkPolicy does not admit your ingress ([Troubleshooting](#troubleshooting)).

## Validate the overlay

Check the rendered overlay on your workstation before anything reaches the cluster.

### Check for leftover placeholders

The validator finds the package's `CHANGE_ME` values, but not the placeholders of this guide. Search the build:

```bash
kubectl kustomize deploy/overlays/prod | grep -nE '<[A-Z_]+>|CHANGE_ME'
```

No output means no placeholder is left.

<details>

<summary>Values that ship as CHANGE_ME</summary>

| Object | Value | Step |
|----|----|----|
| ConfigMap `license-server-config` | `LICENSE_SERVER_WORKSPACE_ID` | [Create the overlay](#create-the-overlay) |
| NetworkPolicy `license-server` | Your ingress controller's namespace | [Connect your ingress](#connect-your-ingress) |
| ServiceAccount `license-server-external-secrets` | The IAM role ARN (with `external-secrets`) | [Provide secrets](#provide-secrets) |
| SecretStore `license-server-secrets-store` | The AWS Region (with `external-secrets`) | [Provide secrets](#provide-secrets) |

</details>

### Run the validator

It needs `bash`, `yq` v4 and `kubectl`, and contacts no cluster, so it also runs in the pipeline that checks your pull requests:

```bash
bash deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/validate/validate.sh --contract deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/contract.yaml --overlay deploy/overlays/prod
```

```
✓ No problems found.
```

| Exit status | Meaning                                       |
|-------------|-----------------------------------------------|
| `0`         | No errors (warnings may be printed)           |
| `1`         | At least one error                            |
| `2`         | A usage or tool problem, such as `yq` missing |

For a pipeline, add `--format json`. Each finding names its check; see [Validator checks](#validator-checks).

> [!IMPORTANT]
> An unknown setting key is only a warning, so a typo does not fail the run. Read the warnings; do not rely on the exit status alone.

Example: an overlay with a typo (`LICENSE_SERVER_WORKSPACEID`) and a password in the settings (`DB_PASSWORD`) reports:

```
⚠ V5 ConfigMap license-server-config-fb7h68tg25: DB_PASSWORD is not a key of this release
⚠ V5 ConfigMap license-server-config-fb7h68tg25: LICENSE_SERVER_WORKSPACEID is not a key of this release
✗ V6 ConfigMap license-server-config-fb7h68tg25: DB_PASSWORD is a credential key; deliver it through a Secret
✗ 1 error, 2 warnings. Fix the errors before you apply.
```

## Deploy

Create the namespace, make sure the Secrets have a source, then apply the overlay in stages with the package's script.

### Before you apply

Make sure these are in place: the External Secrets Operator and its role, or the two Secrets; the database and its accounts (your own MySQL); the storage class (bundled MySQL); your ingress controller, DNS record and TLS Secret.

### Create the namespace

```bash
kubectl create namespace bito-license
```

If your policy asks for Pod Security, label it with the level your database needs ([Prerequisites](#before-you-begin)):

**Bundled MySQL:**

```bash
kubectl label namespace bito-license pod-security.kubernetes.io/enforce=baseline
```

**OR, your own MySQL:**

```bash
kubectl label namespace bito-license pod-security.kubernetes.io/enforce=restricted
```

Run only the one that matches your database: the bundled MySQL runs as root and cannot start under `restricted`.

Without `external-secrets`, create the two Secrets now ([Provide secrets](#provide-secrets)).

### Apply

Run the script with your overlay and namespace:

```bash
deploy/bito-license-server-<VERSION>-<ARCH>/scripts/kustomize-apply.sh deploy/overlays/prod bito-license
```

Before it applies anything, it refuses an overlay that still holds `CHANGE_ME`, a namespace that does not exist or differs from the overlay's `namespace:`, a Secret in the overlay, a Secret that is missing or made both ways, and ExternalSecrets without the operator's CRDs. Then it applies the stages, one line per stage your overlay has:

```
Installing license server 1.0.1 into namespace bito-license
✓ Stage infra applied
✓ Stage pre applied (preflight passed)
✓ Stage db applied (migrate Job complete)
✓ Stage app applied (license-server is ready)
✓ Stage post applied (post-check passed)

✓ License server 1.0.1 is installed in namespace bito-license.
ℹ Next: kubectl -n bito-license exec deploy/license-server -- license-server request
```

<details>

<summary>What each stage applies and waits for</summary>

| Stage | Applies | Waits for |
|----|----|----|
| `infra` | ConfigMaps, NetworkPolicy, SecretStore and ExternalSecrets, the bundled MySQL and its claim | Both ExternalSecrets `Ready`; the MySQL rollout |
| `pre` | The preflight Job (with `preflight`) | The Job completes; stops at once with its log if it fails |
| `db` | The migrate Job (with `migrate-job`) | The Job completes |
| `app` | The server and its Service | The rollout |
| `post` | The post-check Job (with `preflight`) | The Job completes |
| (all) | The whole overlay once more, including objects of yours without a stage label |  |

Each wait lasts up to 600 seconds; set `TIMEOUT` (in seconds) to change that. Every `kubectl` command and its output go to a log file, `LOG_FILE` when you set it, otherwise `/tmp/license-server-apply-<UTC time>.log` (under `TMPDIR` when set), mode 600. The waits look only at Jobs of this release.

</details>

<details>

<summary>If the run stops</summary>

A refusal before any apply ends with `Nothing was applied.` A stage that fails prints what failed, the commands to inspect and to try again, and the log. Earlier stages stay applied. For example:

```
✗ Stage db did not finish: Job license-server-migrate-1-0-1 failed.
  <the last 20 lines of the Job's log>
  Inspect:    kubectl -n bito-license logs job/license-server-migrate-1-0-1
  Try again:  kubectl -n bito-license delete job license-server-migrate-1-0-1, then run this command again
  Log:        /tmp/license-server-apply-<UTC time>.log
```

A failed Job stays failed, and applying again does not start it again: fix the cause, delete the Job, and run the same command again. See [Troubleshooting](#troubleshooting).

</details>

<details>

<summary>The same steps by hand</summary>

Leave out the lines of a stage your overlay has nothing in: the ExternalSecret wait without `external-secrets`, the `rollout status` after stage `infra` without the bundled MySQL, stages `pre` and `post` without `preflight`, and stage `db` without `migrate-job`.

```bash
kubectl -n bito-license apply -k deploy/overlays/prod -l license-server.bito.ai/stage=infra
kubectl -n bito-license wait --for=condition=Ready externalsecret -l license-server.bito.ai/stage=infra --timeout=600s
kubectl -n bito-license rollout status deployment -l license-server.bito.ai/stage=infra --timeout=600s
kubectl -n bito-license apply -k deploy/overlays/prod -l license-server.bito.ai/stage=pre
kubectl -n bito-license wait job -l license-server.bito.ai/stage=pre,app.kubernetes.io/version=<VERSION> --for=condition=complete --timeout=600s
kubectl -n bito-license apply -k deploy/overlays/prod -l license-server.bito.ai/stage=db
kubectl -n bito-license wait job -l license-server.bito.ai/stage=db,app.kubernetes.io/version=<VERSION> --for=condition=complete --timeout=600s
kubectl -n bito-license apply -k deploy/overlays/prod -l license-server.bito.ai/stage=app
kubectl -n bito-license rollout status deployment -l license-server.bito.ai/stage=app --timeout=600s
kubectl -n bito-license apply -k deploy/overlays/prod -l license-server.bito.ai/stage=post
kubectl -n bito-license wait job -l license-server.bito.ai/stage=post,app.kubernetes.io/version=<VERSION> --for=condition=complete --timeout=600s
kubectl -n bito-license apply -k deploy/overlays/prod
```

A failed Job does not end its wait early; read its log when a wait runs long.

</details>

## Verify the deployment

Confirm every Job finished, every pod is ready, and the server answers inside the cluster and through your ingress.

### Check Jobs and pods

```bash
kubectl -n bito-license get jobs -l app.kubernetes.io/version=<VERSION>
kubectl -n bito-license get pods
```

Every Job shows `Complete`, and the server (and the bundled MySQL) are `Running` and ready.

### Read the checks

```bash
kubectl -n bito-license logs job/license-server-preflight-<release>     # ends with "✓ Preflight passed."
kubectl -n bito-license logs job/license-server-post-check-<release>    # ends with "✓ Post-check passed."
```

The preflight prints one line per check, P1 to P7:

```
✓ P1 Secrets present
✓ P2 Secret keys
✓ P3 Database reachable
ℹ P4 TLS not checked (no ConfigMap license-server-db-ca)
✓ P5 Accounts
✓ P6 Database and grants
✓ P7 Server version 8.4.13
✓ Preflight passed.
```

With `external-db`, P4 reads `✓ P4 TLS verified with license-server-db-ca`.

### Ask the server

```bash
kubectl -n bito-license exec deploy/license-server -- license-server status
```

Until you load the key it prints:

```
License
  State:         no key loaded (no_key_installed)

Installs
  None.

⚠ No license key is loaded, so installs are refused. Get one: license-server request, then send the code to Bito.
```

That is expected. Then check the server from outside, through your ingress ([Connect your ingress](#connect-your-ingress), "Check from outside").

> [!NOTE]
> The post-check shows that the server answers inside the cluster. It does not check the license, the access keys or your ingress. Continue with [Activate the license](#activate-the-license).

## Activate the license

The server prints an activation code. Bito turns it into a license key, which you check and then load into Secret `license-server-license`.

### Request the activation code

It uses `LICENSE_SERVER_WORKSPACE_ID` from your overlay; `--workspace <id>` overrides it.

```bash
kubectl -n bito-license exec deploy/license-server -- license-server request
```

```
License server activation request
  Workspace:   <WORKSPACE_ID>
  Install ID:  <install id>

Send this activation code to Bito. It contains no secrets.

BITOACT1.…

ℹ When Bito sends the key, check it with: license-server validate - < key.txt
```

The code is the line that starts with `BITOACT1.`. In a script, take only that line, or use `--raw`:

```bash
kubectl -n bito-license exec deploy/license-server -- license-server request --raw | jq -r .activation_code
```

Send the code to your Bito contact or to <support@bito.ai>. Bito sends back a license key. Save it as `~/key.txt`, outside your Git repository.

### Check the key

Check the key as the server would load it, without loading it:

```bash
kubectl -n bito-license exec -i deploy/license-server -- license-server validate - < ~/key.txt
```

```
License key check
  ✓ size
  ✓ parse
  ✓ kind
  ✓ install_id
  ✓ max_installs
  ✓ workspace
  ✓ product
  ✓ state
  License ID:  lk_…
  Products:    ai-architect, code-review-agent

✓ The key is valid and would replace the loaded key.
ℹ Load it: set license-key in Secret license-server-license, then: kubectl -n <namespace> rollout restart deployment/license-server
```

A refused key, for example one issued for another server, shows the failed check with `✗` and ends with `✗ The key was refused: <reason>. Nothing was changed.` (exit status 1).

### Load the key

Put the key in Secret `license-server-license`, key `license-key`, with the source you chose:

#### AWS Secrets Manager

Set the property `license-key` of your secret to the key, keeping the other properties. Then bring it into the Secret at once, instead of at the next hourly refresh:

```bash
kubectl -n bito-license annotate externalsecret license-server-license force-sync="$(date +%s)" --overwrite
```

**OR**

#### Secrets you created

Write the Secret again with the current hashes and the key, replace it, and delete the file:

```bash
umask 077
TMP=$(mktemp -d)
printf 'access-key-hashes=%s\nlicense-key=%s\n' "$(kubectl -n bito-license get secret license-server-license -o jsonpath='{.data.access-key-hashes}' | base64 -d)" "$(cat ~/key.txt)" > "$TMP/license.env"
kubectl -n bito-license create secret generic license-server-license --from-env-file="$TMP/license.env" --dry-run=client -o yaml | kubectl -n bito-license apply -f -
rm -rf "$TMP"
```

The server reads the Secret only when it starts, so restart it **after** the Secret holds the key. With AWS Secrets Manager, a restart before the ExternalSecret has synced loads the old, empty value. With `reloader`, Reloader restarts the server once the Secret changes; it does not sync the ExternalSecret.

```bash
kubectl -n bito-license rollout restart deployment/license-server
kubectl -n bito-license rollout status deployment/license-server --timeout=600s
```

### Check the loaded key

```bash
kubectl -n bito-license exec deploy/license-server -- license-server status
```

```
License
  State:         valid, 359 days left (expires on <date>, then 30 days of grace)
  License ID:    lk_… (server key)
  Customer:      <your company>
  Workspace:     <WORKSPACE_ID>
  Products:      ai-architect, code-review-agent
  Loaded:        <date and time> UTC
  Installs:      0 of 2 in use, 2 free (shared by all products)

Installs
  None.
```

When the key expires within 30 days, is in its grace period, or every install slot is in use, `status` ends with a `⚠` line that says what to do. Delete `~/key.txt` once the key is loaded.

> [!IMPORTANT]
> The key is bound to this server's install ID, which lives in its database. A reinstall on an empty database is a new server: it refuses the old key (`key_rejected: install_mismatch`), and you activate again.

## Point AI Architect at the server

AI Architect 1.10.22 or later takes its license from this server, whether you installed it with the installer or with its Kustomize package. Each install needs the server's URL, your workspace ID, and a Bito access key whose hash is in `access-key-hashes`.

### What each install needs

| Setting | Value |
|----|----|
| `BITO_CONNECTIVITY` | `offline`: the license comes from your license server, and no service connects to Bito for it |
| `BITO_LICENSE_SERVER_URL` | Your ingress's URL for the server, `https://<YOUR_HOST>`; for an install in the same cluster, `http://license-server.bito-license.svc.cluster.local:8405` |
| `BITO_WORKSPACE_ID` | `<WORKSPACE_ID>`, the workspace the server is licensed for (`LICENSE_SERVER_WORKSPACE_ID`) |
| `BITO_LICENSE_AUTO_REFRESH` | Optional. `true`: the daily license check also fetches the current key, so a renewed license arrives within a day. With the default, `false`, it arrives with a refresh. |
| The install's Bito access key (`BITO_API_KEY`) | The key you hashed in [Provide secrets](#provide-secrets) |

An install fetches the key at start only when it has no usable key and no refusal on record. Otherwise only a refresh fetches it: a restart is not enough.

### Installer-based installs

The installer writes the settings from `install.yaml` (`connectivity: offline`, `license_server_url`, `bito_workspace_id`), or asks for them at install time. Then fetch the key:

```bash
bitoarch license refresh
```

### Kustomize installs

The Kustomize package has no `bitoarch` command. Add the settings to the `literals` of the `bitoarch-env-all` entry in your AI Architect overlay. The access key is `bito-api-key` of `bitoarch-secrets`, in your secret store.

*File:* `kustomization.yaml (your AI Architect overlay)`

```yaml
configMapGenerator:
  - name: bitoarch-env-all
    behavior: merge
    literals:
      - BITO_CONNECTIVITY=offline
      - BITO_LICENSE_SERVER_URL=https://<YOUR_HOST>
      - BITO_WORKSPACE_ID=<WORKSPACE_ID>
```

Apply the overlay as AI Architect's package describes. On an existing install, `kubectl apply -k` gives the ConfigMap a new name and restarts the workloads, and cis-config fetches the key at start when it has none it can use.

To fetch the key at any other time (what `bitoarch license refresh` does), call cis-config's refresh API with the install's access key, through a port-forward:

```bash
kubectl -n <AI_ARCHITECT_NAMESPACE> port-forward svc/ai-architect-config 8081:8081
```

Then, in a second terminal:

```bash
curl -sS -X POST -H "Authorization: Bearer <ACCESS_KEY>" http://localhost:8081/api/v1/license/refresh
```

It answers with the install's license after the attempt. An empty `last_renew_code` means the key was fetched; otherwise it and `last_renew_error` say why not. A 409 means no call was made, and its `message` names the missing setting.

### Check on the server

`license-server status` then lists the install under `Installs`, and `Installs:` counts it.

### Free a slot

An install that is gone keeps its slot until you release it:

```bash
kubectl -n bito-license exec deploy/license-server -- license-server release <install_id> --reason "<why>"
```

```
✓ Released install <install_id>. Its slot is free.
```

## Point Code Review Agent at the server

A Code Review Agent install takes its license from this server in license-server mode: its auth-service fetches the license at start, and there is no activation screen. The Code Review Agent guide, [*Deploying Bito Code Review Agent on Amazon EKS*](https://github.com/gitbito/CodeReviewAgent-Kustomize/blob/main/docs/EKS_DEPLOYMENT_GUIDE.md), covers the install; this page lists what it needs for the license server. Its namespace in these commands is `bito`, as in that guide.

### What each install needs

Set these in the overlay's `config.env` before the first apply (that guide's [Step 7: Configuration settings, License](https://github.com/gitbito/CodeReviewAgent-Kustomize/blob/main/docs/EKS_DEPLOYMENT_GUIDE.md#license)). auth-service keeps the workspace ID from its first start and refuses a different one later.

| Setting | Set it to |
|----|----|
| `licenseServerUrl` | Your ingress's URL for the server, `https://<YOUR_HOST>`, with no user name or password; for an install in the same cluster, `http://license-server.bito-license.svc.cluster.local:8405` |
| `licenseWorkspaceId` | `<WORKSPACE_ID>`: the workspace the server is licensed for (`LICENSE_SERVER_WORKSPACE_ID`), and the one AI Architect uses, if you run it |
| `licenseEnvironment` | `production` |
| `licenseServerAllowHttp` | `true` (the default) accepts an `http://` URL; `false` accepts only `https://` |

The access key goes in Secrets Manager, never in `config.env`: property `license-server-access-key` of the install's secret, which becomes Secret `license-server-access` (that guide's [Step 3: Provide secrets](https://github.com/gitbito/CodeReviewAgent-Kustomize/blob/main/docs/EKS_DEPLOYMENT_GUIDE.md#step-3-provide-secrets)). Use a Bito access key whose hash is in `access-key-hashes` ([Provide secrets](#provide-secrets)). Without Secrets Manager, create that Secret yourself, as section 3 of the package's `kustomize/README.md` describes under License-server mode.

Over `http://` the access key travels unencrypted, so keep that path inside your network. Over `https://`, the server's certificate must come from a publicly trusted CA: private CAs aren't supported.

### Check the license

```bash
curl -sS https://<CRA_HOST>/auth/api/license/status | jq '{state, usable, reason, source, workspace_id}'
```

`source` is `license-server`, `workspace_id` is your `licenseWorkspaceId`, and `usable` turns `true` once the key is fetched; if it does not, `reason` says why. The license screen then names the problem in its title, for example "No free installation slot on the license server". Fix it on the license server, then press **Fetch license**. `license-server status` then lists the install under `Installs`.

### Renew, change the key, uninstall

**Renew.** Once the renewed key is loaded on the server ([Activate the license](#activate-the-license)), an admin presses **Refresh license** in **Workspace Settings → License**.

**Change the access key.** Change `license-server-access-key` in Secrets Manager, force the sync of `license-server-access`, then restart auth-service, which reads the key at start:

```bash
kubectl -n bito annotate externalsecret license-server-access force-sync="$(date +%s)" --overwrite
kubectl -n bito rollout restart deploy/auth-service
```

**Uninstall.** When you will delete the install's data (the namespace or the volumes), first free its slot while auth-service still runs, or the slot stays counted. It prints `"released":true`:

```bash
kubectl -n bito exec deploy/auth-service -- /opt/bito/auth-service/auth-service license release
```

Keeping the data keeps the slot. If the install is already gone, free its slot on the server, as below.

### Free a slot

On the server, an install that is gone keeps its slot until you release it, whatever its product:

```bash
kubectl -n bito-license exec deploy/license-server -- license-server release <install_id> --reason "<why>"
```

```
✓ Released install <install_id>. Its slot is free.
```

## Configuration settings

The server takes two settings from your overlay. Credentials never go there.

### Set a setting

Add `KEY=value` lines to `literals` of the `configMapGenerator` entry `license-server-config`, with `behavior: merge`:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
configMapGenerator:
  - name: license-server-config
    behavior: merge
    literals:
      - LICENSE_SERVER_ENV=production
      - LICENSE_SERVER_WORKSPACE_ID=<WORKSPACE_ID>
```

The package generates `license-server-config` from `kustomize/base/infra/license-server-config.env`, and the server reads it. A change gives the ConfigMap a new name, so the server restarts by itself. No Job runs again.

> [!WARNING]
> Credentials never go in `literals`; they belong in the Secrets ([Provide secrets](#provide-secrets)). The validator fails a key listed under `credentials` in `kustomize/contract.yaml`, or one that matches its patterns (`*PASSWORD*`, `*KEY*`, `*SECRET*`, `*TOKEN*` and others).

### The keys of this release

| Key | Package value | Change it? |
|----|----|----|
| `LICENSE_SERVER_WORKSPACE_ID` | empty; `CHANGE_ME` in the examples | **Required.** Your Bito workspace number. |
| `LICENSE_SERVER_ENV` | `production` | Only if Bito says so. |
| `DB_MIGRATE_ON_START` | `true`; `false` with `migrate-job` | No. Choose with the `migrate-job` component. |
| `LICENSE_SERVER_PORT`, `LICENSE_SERVER_ADMIN_PORT` | `8405`, `8406` | No. The pod's port, the Service, the NetworkPolicy and the `license-server` command use these. |

`configKeys` in `kustomize/contract.yaml` lists every key the release knows, and which are required.

### Settings that need a patch

<details>

<summary>CPU and memory</summary>

The server requests 50m CPU and 64Mi memory, with a 256Mi memory limit; the bundled MySQL requests 100m CPU and 512Mi, with a 1Gi limit. To change them:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target: {kind: Deployment, name: license-server}
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources
        value:
          requests: {cpu: 100m, memory: 128Mi}
          limits: {memory: 512Mi}
  - target: {kind: Deployment, name: license-server-mysql}
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources
        value:
          requests: {cpu: 250m, memory: 1Gi}
          limits: {memory: 2Gi}
```

Leave out the second entry without the bundled MySQL. MySQL's buffer pool stays 256 MiB whatever its memory limit.

</details>

## The license-server command

The `license-server` command runs inside the server's pod and talks to its admin API, which listens only on the pod's loopback address.

### Run it

```bash
kubectl -n bito-license exec deploy/license-server -- license-server --help
kubectl -n bito-license exec deploy/license-server -- license-server status --help
```

### Commands

<table>
<thead>
<tr>
<th>Group</th>
<th>Command</th>
<th>Does</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3">Setup</td>
<td><code>request [--workspace &lt;id&gt;]</code></td>
<td>Prints this server's activation code to send to Bito</td>
</tr>
<tr>
<td><code>validate &lt;file|-&gt;</code></td>
<td>Checks the key Bito sends before you load it</td>
</tr>
<tr>
<td><code>hash-key [-]</code></td>
<td>Prints the access-key hash for <code>access-key-hashes</code> (<code>LICENSE_SERVER_ACCESS_KEY_HASHES</code>). Needs no server.</td>
</tr>
<tr>
<td rowspan="2">Status</td>
<td><code>status [--raw]</code></td>
<td>Shows the loaded key, its products and every install, with a warning when a step is due</td>
</tr>
<tr>
<td><code>version</code></td>
<td>Prints the build version</td>
</tr>
<tr>
<td>Installs</td>
<td><code>release &lt;id&gt; --reason &lt;text&gt;</code></td>
<td>Frees the slot of an install that is gone</td>
</tr>
<tr>
<td>Server</td>
<td><code>serve</code>, <code>migrate</code></td>
<td>Run in the pod and in the migrate Job; not for you to call</td>
</tr>
</tbody>
</table>

Each admin command takes `--raw` to print the admin API's JSON as is. Exit status: 0 done, 1 refused, 2 the server could not be reached or failed.

<details>

<summary>Hash a key with the running server</summary>

Once the server runs, you can hash a key in its pod instead of with Docker. Save the key as `~/newkey.txt` first, outside your Git repository:

```bash
kubectl -n bito-license exec -i deploy/license-server -- license-server hash-key - < ~/newkey.txt
```

</details>

## Container images

Run the package's images from Docker Hub or from your own registry.

### The images

| Image | Used by |
|----|----|
| `docker.io/bitoai/license-server:<VERSION>` | The server, the migrate Job, the post-check Job. Multi-architecture (amd64, arm64). |
| `docker.io/library/mysql:8.4.13` | The bundled MySQL and the preflight Job |

The package pins images by tag. `kustomize/contract.yaml` lists them with their tags.

### Your own registry

Copy both images to your registry, keeping their tags. Then add to your overlay:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
images:
  - name: docker.io/bitoai/license-server
    newName: <REGISTRY>/bitoai/license-server
  - name: docker.io/library/mysql
    newName: <REGISTRY>/library/mysql
```

Keep the last part of each repository name (`license-server`, `mysql`) and the tag: the validator recognises an image by that part and checks its tag (check V8). With Amazon ECR and nodes that may pull from it, no pull secret is needed. Otherwise create one and add it to the pods:

```bash
kubectl -n bito-license create secret docker-registry <PULL_SECRET> --docker-server=<REGISTRY> --docker-username=<USER> --docker-password=<PASSWORD>
```

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
patches:
  - target: {kind: Deployment}
    patch: |-
      - op: add
        path: /spec/template/spec/imagePullSecrets
        value: [{name: <PULL_SECRET>}]
  - target: {kind: Job}
    patch: |-
      - op: add
        path: /spec/template/spec/imagePullSecrets
        value: [{name: <PULL_SECRET>}]
```

> [!NOTE]
> Changing `images:` or the pull secret after a release's Jobs ran makes `kubectl apply` refuse those Jobs. Delete them first ([Troubleshooting](#troubleshooting)).

## Validator checks

What each check of `kustomize/validate/validate.sh` reports, and how to fix it.

| Check | Reports | Fix |
|----|----|----|
| V1 | The overlay does not build. The `kubectl` message is not shown. | Run `kubectl kustomize deploy/overlays/prod` and read the error. |
| V2 | An object or Job of the package carries another release. | Point the overlay at one package; do not set `nameSuffix`. |
| V3 | An object has no namespace. | Set `namespace:` in the overlay. |
| V4 | `license-server-config` is missing or given twice, `LICENSE_SERVER_WORKSPACE_ID` is missing or still `CHANGE_ME`, or any value still holds `CHANGE_ME`. | Set the value it names; do not set `namePrefix`. |
| V5 | A setting key this release does not know (warning), or a renamed key. | Check the key against `configKeys` in `contract.yaml`. |
| V6 | A Secret with data anywhere, or a credential key in a ConfigMap. | Move the value to the Secrets. |
| V7 | An ExternalSecret does not map every key its Secret needs. | Keep the component's entries when you patch it. |
| V8 | An image of the package carries another tag than this release's. | Keep the tag when you point `images:` at your registry. |
| V9 | Two components that must not be combined, such as `bundled-mysql` and `external-db`. | Keep one. Do not remove the components' markers. |

### Options

| Option | Purpose |
|----|----|
| `--contract <file>` | The package's `kustomize/contract.yaml` |
| `--overlay <dir>` | Your overlay; built with `kubectl kustomize` |
| `--file <file>` | A build you rendered yourself, for overlays that need build flags or plugins |
| `--format json` | One JSON document, for a pipeline |

Run it on the whole overlay you deploy, not on a stage of it. Values of ConfigMaps and Secrets are never printed.

## Complete overlay example

A full overlay for EKS with the bundled MySQL on gp3, secrets from AWS Secrets Manager read with IRSA, the migrate Job, the checks, Reloader and an ingress-nginx controller. It builds and passes the validator of release 1.0.1.

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: bito-license

resources:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/base
  - ingress-license-server.yaml

components:
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/bundled-mysql
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/migrate-job
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/external-secrets
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/preflight
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/reloader
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/storage-eks

configMapGenerator:
  - name: license-server-config
    behavior: merge
    literals:
      - LICENSE_SERVER_ENV=production
      - LICENSE_SERVER_WORKSPACE_ID=<WORKSPACE_ID>

patches:
  - target: {kind: NetworkPolicy, name: license-server}
    patch: |-
      - op: replace
        path: /spec/ingress/0/from
        value:
          - namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: <INGRESS_NAMESPACE>
  - target: {kind: ServiceAccount, name: license-server-external-secrets}
    patch: |-
      - op: replace
        path: /metadata/annotations/eks.amazonaws.com~1role-arn
        value: arn:aws:iam::<ACCOUNT_ID>:role/<SECRETS_READER_ROLE>
  - target: {group: external-secrets.io, kind: SecretStore, name: license-server-secrets-store}
    patch: |-
      - op: replace
        path: /spec/provider/aws/region
        value: <REGION>
  - target: {group: external-secrets.io, kind: ExternalSecret, name: license-server-db}
    patch: |-
      - op: add
        path: /spec/data/-
        value:
          secretKey: mysql-root-password
          remoteRef:
            key: license-server/platform
            property: mysql-root-password
```

`ingress-license-server.yaml` is the Ingress from [Connect your ingress](#connect-your-ingress). The secret `license-server/platform` holds the eight properties of the bundled MySQL ([Provide secrets](#provide-secrets)).

<details>

<summary>Your MySQL with TLS instead</summary>

Remove `bundled-mysql`, `storage-eks` and the `mysql-root-password` patch, then add:

*File:* `deploy/overlays/prod/kustomization.yaml`

```yaml
components:
  # after migrate-job
  - ../../bito-license-server-<VERSION>-<ARCH>/kustomize/components/external-db

configMapGenerator:
  # beside license-server-config
  - name: license-server-db-ca
    files:
      - ca.pem=db-ca.pem
    options:
      disableNameSuffixHash: true
      labels:
        license-server.bito.ai/stage: infra
```

and the `mysql-tls`, `mysql-migrate-user` and `mysql-migrate-password` patch of [Set up the database](#set-up-the-database). That overlay also builds and passes the validator.

</details>

## Day-2 operations

Change settings and Secrets, rotate the access key, upgrade and roll back with the same overlay.

### Change a setting

Edit `literals` of `license-server-config` ([Configuration settings](#configuration-settings)), validate, then apply. The server restarts by itself; no Job runs again.

```bash
kubectl -n bito-license apply -k deploy/overlays/prod
```

### Change a Secret

`kubectl apply -k` does not change a Secret, because the overlay holds none.

- **AWS Secrets Manager:** change the property, then bring it in at once:

```bash
kubectl -n bito-license annotate externalsecret license-server-db license-server-license force-sync="$(date +%s)" --overwrite
```

- **Secrets you created:** write an env file with every key of that Secret to a private temporary folder (`umask 077; TMP=$(mktemp -d)`, then `"$TMP/db.env"`), replace the Secret, and delete the file:

```bash
kubectl -n bito-license create secret generic license-server-db --from-env-file="$TMP/db.env" --dry-run=client -o yaml | kubectl -n bito-license apply -f -
rm -rf "$TMP"
```

The server reads its Secrets only when it starts. With `reloader`, the server restarts by itself. Without it:

```bash
kubectl -n bito-license rollout restart deployment/license-server
```

> [!WARNING]
> With the bundled MySQL, a new password in `license-server-db` does not change the account in MySQL: MySQL read it only on its first start.

### Rotate the access key

While both hashes are listed, both keys work.

1.  Hash the new key ([The license-server command](#the-license-server-command)) and add the hash after a comma: `<old-hash>,<new-hash>`. Change the Secret as above, and restart the server.
2.  Move every install to the new key, then fetch. On an installer-based AI Architect install:

```bash
bitoarch update-api-key
bitoarch license refresh
```

On a Kustomize AI Architect install, change `bito-api-key` in your secret store, bring it to the pods as the package's `kubectl/README.md` describes under Secret rotation, then call the refresh API with the new key ([Point AI Architect at the server](#point-ai-architect-at-the-server)). On Code Review Agent, change the key as [Point Code Review Agent at the server](#point-code-review-agent-at-the-server) describes.

3.  Remove the old hash, so `access-key-hashes` holds only `<new-hash>`. Change the Secret and restart again. From then on, the old key gets 401.

### Upgrade

1.  Back up the database, and the Secrets if you created them ([Back up and restore](#back-up-and-restore)). A rollback after a migration needs this backup.
2.  Download and unpack the new package next to the old one ([Download the package](#download-the-package)).
3.  Change every `bito-license-server-<OLD_VERSION>-<ARCH>` path in your overlay to the new folder. Compare the example overlay you started from, and carry any change into yours:

```bash
diff -r deploy/bito-license-server-<OLD_VERSION>-<ARCH>/kustomize/examples/overlays/bundled-db deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/examples/overlays/bundled-db
```

4.  [Validate](#validate-the-overlay) against the new contract, then run the new package's script. With `migrate-job`, the new release's Job migrates the schema, and the new server refuses to start until it has completed.

```bash
deploy/bito-license-server-<VERSION>-<ARCH>/scripts/kustomize-apply.sh deploy/overlays/prod bito-license
kubectl -n bito-license exec deploy/license-server -- license-server version
```

5.  `kubectl apply` removes nothing. List what the older release left, review it, then delete the old Jobs. Delete an old ConfigMap by name once the new server runs.

```bash
kubectl -n bito-license get deployment,job,configmap,service -l 'license-server.bito.ai/stage,app.kubernetes.io/version!=<VERSION>'
kubectl -n bito-license delete job -l 'license-server.bito.ai/stage,app.kubernetes.io/version!=<VERSION>'
```

### Roll back

When the new release changed the database, restore the backup too: the older server does not undo the newer release's changes. Installs registered or released since the backup are then lost from the server.

```bash
kubectl -n bito-license scale deployment/license-server --replicas=0
```

Load the backup when needed ([Back up and restore](#back-up-and-restore)), point the overlay back at the older package, and run the older package's script. The apply sets the replica count back. After a restore, fetch the key again on every AI Architect install that uses this server: `bitoarch license refresh`, or on a Kustomize install the refresh API ([Point AI Architect at the server](#point-ai-architect-at-the-server)).

### Uninstall

**Keep the data.** Delete the workloads; the volume claim and the Secrets stay, so a later install with the same overlay gets the same server back:

```bash
kubectl -n bito-license delete deployment,service,job,configmap,networkpolicy -l app.kubernetes.io/part-of=license-server
```

**Purge.** Delete the namespace (or the claim `license-server-mysql`, or your own database):

```bash
kubectl delete namespace bito-license
```

> [!WARNING]
> A purge loses the server's identity. A new server is a new server to Bito: a Bito admin must retire the old server's install, and you activate the license again. Back up first if you may need the old server back.

What happens to the EBS volume depends on the storage class's reclaim policy. With `Delete` (the `gp3` class in [Configure storage](#configure-storage)), deleting the claim deletes the volume and its data. With `Retain`, the volume stays; to delete it with the claim, switch its PersistentVolume to `Delete` first:

```bash
kubectl get pv | grep bito-license/license-server-mysql
kubectl patch pv <PV_NAME> -p '{"spec":{"persistentVolumeReclaimPolicy":"Delete"}}'
```

## Back up and restore

Keep the database, the Secrets you created, and your overlay. Scripted backup and restore for Kubernetes come in a later release; until then, use these commands.

### What to keep

| What | Why |
|----|----|
| The database | It holds the server's identity and its installs. Without it, the license must be activated again. |
| The two Secrets | The database passwords, the access-key hashes and the license key. With AWS Secrets Manager, the store holds them. |
| Your overlay | It is in your Git repository and holds no Secret. |

Keep the backup files like the database: they hold passwords and the key.

### Back up

**Bundled MySQL.** The password and the database name are read inside the MySQL container, so nothing is printed:

```bash
kubectl -n bito-license exec deploy/license-server-mysql -- sh -c 'exec mysqldump --single-transaction -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' > license-server.sql
```

**Your own MySQL.** Use your own consistent backup of the whole database, for example an RDS snapshot.

**The Secrets, if you created them yourself:**

```bash
kubectl -n bito-license get secret license-server-db license-server-license -o yaml > secrets-backup.yaml
```

### Restore

1.  Stop the server:

```bash
kubectl -n bito-license scale deployment/license-server --replicas=0
```

2.  Load the dump. Bundled MySQL:

```bash
kubectl -n bito-license exec -i deploy/license-server-mysql -- sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' < license-server.sql
```

3.  If you created the Secrets yourself and they are gone, apply them from the backup. Skip this with AWS Secrets Manager.

```bash
grep -v -E '^ +(resourceVersion|uid|creationTimestamp):' secrets-backup.yaml | kubectl -n bito-license apply -f -
```

4.  Start the server and check it:

```bash
kubectl -n bito-license scale deployment/license-server --replicas=1
kubectl -n bito-license rollout status deployment/license-server --timeout=600s
kubectl -n bito-license exec deploy/license-server -- license-server status
```

5.  On every AI Architect install that uses this server, fetch the key again: `bitoarch license refresh`, or on a Kustomize install the refresh API ([Point AI Architect at the server](#point-ai-architect-at-the-server)). A restart of the install is not enough: an install that has a key fetches it again only when you refresh it.

The bundled MySQL keeps the passwords it was first started with. In a new namespace, install with the same Secret `license-server-db` as before.

## Troubleshooting

Common symptoms, their likely causes, and where to look first. Each refusal or failure of the apply script names the fix and its log file.

### The apply script refuses

| Symptom | Likely cause | Look at |
|----|----|----|
| `✗ CHANGE_ME is still set in …` | The workspace, the ingress namespace, the role ARN or the Region is not set | [Validate the overlay](#validate-the-overlay) |
| `✗ Namespace bito-license was not found …` | The namespace does not exist, or the overlay names another | [Deploy](#deploy) |
| `✗ The build holds Secret …` | A Secret or `secretGenerator` in the overlay | Remove it; [Provide secrets](#provide-secrets) |
| `✗ Secret … is not in namespace bito-license and no ExternalSecret of the overlay makes it` | The Secret was not created, and `external-secrets` is not listed | [Provide secrets](#provide-secrets) |
| `✗ Secret … exists in namespace bito-license and is also the target of ExternalSecret …` | Both sources at once | Delete the Secret you created, or leave `external-secrets` out |
| `✗ The overlay has ExternalSecrets, but the External Secrets Operator's CRDs are not in the cluster` | The operator is not installed | Install it (0.16.0 or later) |
| `✗ ConfigMap license-server-db-ca is neither in the overlay nor in namespace bito-license` | `external-db` without the CA bundle entry | [Set up the database](#set-up-the-database) |

### Secrets and start-up

| Symptom | Likely cause | Look at |
|----|----|----|
| The run stops at the wait for the ExternalSecrets | The SecretStore is not ready (role ARN, trust policy, Region, no egress to AWS); or a property is missing from the secret, or access is denied | `kubectl -n bito-license describe secretstore license-server-secrets-store`, `kubectl -n bito-license describe externalsecret license-server-db` |
| A pod in `CreateContainerConfigError` | A Secret or one of its keys is missing | `kubectl -n bito-license describe pod -l app.kubernetes.io/name=license-server` |
| Bundled MySQL in `CreateContainerConfigError` | The `mysql-root-password` patch or property is missing | [Provide secrets](#provide-secrets) |
| The server exits: `✗ No access-key hashes are set.` | `access-key-hashes` is empty | [Provide secrets](#provide-secrets) |
| The server exits: `✗ access-key-hashes entry 1 is not a SHA-256 hash (64 hex characters).` | The Secret holds a key, not its hash | Put the output of `hash-key` there |
| Pods refused by Pod Security | The bundled MySQL in a `restricted` namespace | `kubectl -n bito-license get events --field-selector reason=FailedCreate` |
| A Secret change restarted nothing | Reloader is missing, or does not watch the namespace | Restart by hand ([Day-2 operations](#day-2-operations)) |

### Database and Jobs

| Symptom | Likely cause | Look at |
|----|----|----|
| The preflight failed at a check | The line of the first `✗` check names the fix: P1 Secret missing, P2 key empty or with a line break, P3 database unreachable, P4 CA bundle or host name, P5 login (MySQL error 1045), P6 database or grant missing, P7 not MySQL 8.0 or 8.4 | `kubectl -n bito-license logs job/license-server-preflight-<release>` |
| The migrate Job failed | The database is unreachable or a grant is missing | `kubectl -n bito-license logs job/license-server-migrate-<release>` |
| `spec.template: field is immutable` on a Job | `images:`, a pull secret or a component changed after the release's Jobs ran | Delete the Job it names, then run the script again |
| The server exits: `The database schema is older than this server` | With `migrate-job`, this release's Job has not completed | The migrate Job's log |
| `x509: certificate signed by unknown authority` | The CA bundle did not sign the database's certificate, or `external-db` is not listed | [Set up the database](#set-up-the-database) |
| `x509: … certificate is valid for …, not …` | `mysql-host` is an IP address or an alias, not the name on the certificate | Set `mysql-host` to `<DB_HOST>` |
| The server exits: `db.ca_file needs db.tls=true` | `external-db` without `mysql-tls=true` | Set `mysql-tls` to `true`; delete the migrate Job |
| The MySQL claim stays `Pending` | No `gp3` class or EBS CSI driver; no default class | `kubectl -n bito-license get pvc license-server-mysql`, `kubectl get storageclass` |

A failed Job stays failed: fix the cause, delete the Job, and run the script again.

```bash
kubectl -n bito-license delete job license-server-preflight-<release>
deploy/bito-license-server-<VERSION>-<ARCH>/scripts/kustomize-apply.sh deploy/overlays/prod bito-license
```

### Ingress and license

| Symptom | Likely cause | Look at |
|----|----|----|
| Requests through your ingress time out | The NetworkPolicy does not admit your controller's namespace or pods, or your load balancer's subnets | `kubectl -n bito-license get networkpolicy license-server -o yaml` |
| A fetch answers 401 | The install's access key is not among the hashes, or the server has not restarted since the Secret changed | Hash the install's key and compare with `access-key-hashes` |
| A request answers 413 | A client or proxy sends something other than the license calls | What your ingress forwards |
| `request` refuses: `✗ No workspace given.` | `LICENSE_SERVER_WORKSPACE_ID` is not set | [Create the overlay](#create-the-overlay) |
| `status` shows `key_rejected: install_mismatch` | The key was issued for another install ID: the database was purged or rebuilt | Restore the database, or clear `license-key` and activate again |
| `✗ Could not reach the license server's admin API` | The command ran outside the pod, or the server is not running | `kubectl -n bito-license logs deploy/license-server` |
| Installs show unknown or inactive after a restore | They have not fetched since | `bitoarch license refresh` on each AI Architect install, or the refresh API on a Kustomize install ([Point AI Architect at the server](#point-ai-architect-at-the-server)) |
| Code Review Agent: the license screen says "No free installation slot on the license server", "The license server didn't accept this installation's access key", "Bito can't reach the license server" or "The license server has no license for this workspace" | Every slot is in use, the access key's hash is not in `access-key-hashes`, the server is unreachable, or the workspace ID differs | The steps on the screen and the `reason` in the license status, then **Fetch license** ([Point Code Review Agent at the server](#point-code-review-agent-at-the-server)) |
| Code Review Agent: the key is refused, or `workspace_id` in the license status is not your `licenseWorkspaceId` | The key is for another workspace, or `licenseWorkspaceId` was changed after the first start (the install keeps the first one) | `curl https://<CRA_HOST>/auth/api/license/status`; `kubectl -n bito logs deploy/auth-service \| grep 'refusing workspace id'` |
| Code Review Agent cannot reach the server over `https://`: a certificate error | The server's certificate isn't from a publicly trusted CA. Private CAs aren't supported. | Use a certificate from a public CA on your ingress |

For Bito support, send the output of:

```bash
kubectl -n bito-license exec deploy/license-server -- license-server status --raw
```

## Known limitations

What this release does not support, and what to do instead.

| Limitation | What to do |
|----|----|
| The package creates no Ingress. The `nginx`, `nginx-tls`, `ingress` and `byo-ingress-*` components ship but are not supported. | Route through your own ingress controller or load balancer ([Connect your ingress](#connect-your-ingress)). |
| Internet-facing exposure is not supported. Neither AI Architect nor Code Review Agent can trust a certificate from a private CA on your ingress. | Expose the server inside your network. |
| No Argo CD or Flux examples ship with the package. | Apply with `scripts/kustomize-apply.sh`, or follow the stage order by hand. |
| No scripted backup or restore on Kubernetes. | Use the commands in [Back up and restore](#back-up-and-restore). |
| The bundled MySQL reads its passwords only on the first start. | Do not rotate them in the Secret; keep them with the backups. |
| The validator does not detect this guide's placeholders; an unknown setting is only a warning. | Run the placeholder search in [Validate the overlay](#validate-the-overlay) and read the warnings. |
| The NetworkPolicy does nothing without NetworkPolicy enforcement. | Turn on the VPC CNI's network policy agent, or use a CNI that enforces it. |

© 2026 Bito Inc. All rights reserved. · For help, contact <support@bito.ai>
