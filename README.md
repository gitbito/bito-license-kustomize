<!-- PROJECT SHIELDS -->

[![Visit bito.ai][bito-shield]][bito-url]
[![Issues][issues-shield]][issues-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
<h3 align="center">Bito License Server (Kustomize)</h3>

  <p align="center">
    License server for self-hosted Bito Code Review Agent and Bito AI Architect.
    <br />
    <a href="docs/EKS_DEPLOYMENT_GUIDE.md"><strong>Read the EKS deployment guide »</strong></a>
    <br />
    <br />
    <a href="https://github.com/gitbito/bito-license-kustomize/releases">Releases</a>
    ·
    <a href="https://bito.ai/">Learn more</a>
  </p>
</div>

<br />

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of contents</summary>
  <ol>
    <li><a href="#1-overview">Overview</a></li>
    <li><a href="#2-installation-requirements">Installation requirements</a></li>
    <li><a href="#3-installation-instructions">Installation instructions</a></li>
    <li><a href="#4-connecting-code-review-agent-and-ai-architect">Connecting Code Review Agent and AI Architect</a></li>
    <li><a href="#5-container-images">Container images</a></li>
    <li><a href="#6-upgrading-the-license-server">Upgrading the license server</a></li>
    <li><a href="#7-troubleshooting-guide">Troubleshooting guide</a></li>
    <li><a href="#8-known-limitations">Known limitations</a></li>
    <li><a href="#9-support--contact">Support & contact</a></li>
  </ol>
</details>

<br />

<!-- Overview -->

## 1. Overview

The **Bito License Server** holds your Bito license and hands it to your self-hosted Bito installs: **[Code Review Agent](https://github.com/gitbito/CodeReviewAgent-Kustomize)** and **[AI Architect](https://github.com/gitbito/ai-architect)**. It counts installs against the license's install limit. Your installs call it over HTTPS. It never calls Bito, and it makes no AWS calls.

The license server ships as a **Kustomize package**. You describe your environment in your own Kustomize overlay, validate it on your workstation, apply it to the cluster in stages, then load your license.

---

### What you deploy

| Workload | Kind | Role |
|----------|------|------|
| `license-server` | Deployment and Service | The server, one replica. Service port 8405 |
| `license-server-mysql` | Deployment and Service | MySQL 8.4 on a 5Gi volume, only when you choose the bundled database |
| `license-server-migrate-<release>` | Job | Creates and updates the database schema before the server starts |
| `license-server-preflight-<release>`, `license-server-post-check-<release>` | Job | Checks the Secrets and the database before the schema changes, and the server after the install |
| `license-server` | NetworkPolicy | Admits only your ingress controller to port 8405 |

> [!IMPORTANT]
> The package creates no Ingress. Your own ingress controller or load balancer routes to Service `license-server`, port 8405, and terminates TLS.

---

### Licensing and deployment topologies

What a license covers comes from your contract: Code Review Agent, AI Architect, or both. Install the license server **before** either product.

| Your setup | What to install |
|------------|-----------------|
| Code Review Agent and AI Architect in the **same cluster** | One license server. Both products point to it and use the same Bito workspace ID |
| Code Review Agent and AI Architect in **different clusters** | One license server per cluster, each with its own license |
| One product only | One license server in that cluster |

Activation needs no connection from the server to Bito: the server prints an activation code, which contains no secrets, and you exchange it with Bito for a license key.

* * *

<!-- Installation requirements -->

## 2. Installation requirements

Before you start, make sure your environment meets the following requirements. The [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md#before-you-begin) lists every item by component.

### **Tools on your workstation**

| Tool | Used for |
|------|----------|
| `kubectl` 1.27 or newer | Building and applying the overlay, and running `license-server` in the pod |
| `yq` v4 (Mike Farah) | The validator. Other programs named `yq` are refused |
| `bash` | `scripts/kustomize-apply.sh` and `kustomize/validate/validate.sh` |
| `openssl` | The bundled MySQL's passwords |
| Docker (optional) | Hashing your Bito access key with the server's image. `sha256sum` or `shasum` also works |
| AWS CLI | The IAM role and the Secrets Manager secret |
| `curl`, `tar` | Downloading and unpacking the package |

### **Cluster**

| Needed for | What |
|------------|------|
| Every install | The namespace (the package has no Namespace object) |
| Every install | NetworkPolicy enforcement (the VPC CNI's network policy agent, or a CNI such as Calico) |
| Every install | Your ingress controller or load balancer, with a host name and a TLS certificate |
| Secrets in AWS Secrets Manager | External Secrets Operator 0.16.0 or later, installed by you, and an IAM role (IRSA or EKS Pod Identity) |
| Secrets Manager with IRSA, on a private cluster | Interface VPC endpoints for Secrets Manager (`com.amazonaws.<REGION>.secretsmanager`) and STS (`com.amazonaws.<REGION>.sts`) |
| Bundled MySQL | A ReadWriteOnce block storage class (gp3 with the `storage-eks` component). Never NFS |
| Your own MySQL | MySQL 8.0 or 8.4 (Amazon RDS or Aurora MySQL 3), already running, with the database and accounts of `kustomize/docs/database-grants.sql` |

> [!NOTE]
> - **Resources:** the server requests 50m CPU and 64Mi memory (256Mi limit). The bundled MySQL requests 100m CPU and 512Mi (1Gi limit).
> - **Pod Security:** `restricted` with your own MySQL. `baseline` with the bundled MySQL, which starts as root.
> - **Architecture:** the images are multi-architecture (amd64 and arm64).

### **Network access**

- **Into the server:** only your ingress controller's pods, or your load balancer's subnets, on port 8405.
- **From the server:** only to MySQL. It never calls Bito or AWS.
- **From your Code Review Agent and AI Architect installs:** HTTPS to the server's host name.

### **Bito workspace and access key**

| You need | Where to get it |
|----------|-----------------|
| A Bito workspace and its **workspace ID** | Sign in to `alpha.bito.ai` and open [Advanced settings](https://alpha.bito.ai/home/advance-settings) |
| A Bito **access (API) key** for that workspace | Generate it at [alpha.bito.ai/home/advanced](https://alpha.bito.ai/home/advanced). Your installs send it with every request; the server keeps only its SHA-256 hash |

* * *

<!-- Installation instructions -->

## 3. Installation instructions

Every command runs from the root of the Git repository that holds your overlay. The namespace in every example is `bito-license`.

### Step 1: Download the package

Pick the file for your nodes' architecture (`kubectl get nodes -L kubernetes.io/arch`). The amd64 and arm64 files of a release are identical apart from the name.

```bash
curl -fLO https://github.com/gitbito/bito-license-kustomize/releases/download/<VERSION>/bito-license-server-<VERSION>-<ARCH>.tar.gz
```

Bito tells you the version.

### Step 2: Unpack next to your overlay

Keep the package unchanged in your Git repository. An upgrade then adds one folder and changes one path.

```bash
mkdir -p deploy && tar -xzf bito-license-server-<VERSION>-<ARCH>.tar.gz -C deploy
rm bito-license-server-<VERSION>-<ARCH>.tar.gz
```

```
deploy/
├── bito-license-server-<VERSION>-<ARCH>/   # the package, never edited
└── overlays/
    └── prod/
        └── kustomization.yaml               # your overlay
```

### Step 3: Create your overlay

Copy an example overlay: `bundled-db` for the bundled MySQL, or `external-db` for your own MySQL.

```bash
mkdir -p deploy/overlays/prod
cp deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/examples/overlays/bundled-db/kustomization.yaml deploy/overlays/prod/
```

Change every `../../../` prefix in the copy to `../../bito-license-server-<VERSION>-<ARCH>/kustomize/`, then set your workspace ID:

```yaml
configMapGenerator:
  - name: license-server-config
    behavior: merge
    literals:
      - LICENSE_SERVER_ENV=production
      - LICENSE_SERVER_WORKSPACE_ID=<WORKSPACE_ID>
```

### Step 4: Provide the Secrets

The server reads two Secrets, `license-server-db` and `license-server-license`, either from AWS Secrets Manager through the External Secrets Operator, or created by you. Hash the Bito access key first:

```bash
docker run --rm -it docker.io/bitoai/license-server:<VERSION> hash-key
```

Without Docker, use `sha256sum` (on macOS, `shasum -a 256`). Paste the key without a `Bearer ` prefix and press Enter:

```bash
read -rs KEY && printf '%s' "$KEY" | sha256sum | cut -d' ' -f1; unset KEY
```

### Step 5: Validate the overlay

```bash
kubectl kustomize deploy/overlays/prod | grep -nE '<[A-Z_]+>|CHANGE_ME'
bash deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/validate/validate.sh \
  --contract deploy/bito-license-server-<VERSION>-<ARCH>/kustomize/contract.yaml \
  --overlay deploy/overlays/prod
```

### Step 6: Deploy

```bash
kubectl create namespace bito-license
deploy/bito-license-server-<VERSION>-<ARCH>/scripts/kustomize-apply.sh deploy/overlays/prod bito-license
```

The script applies five stages in order: `infra → pre → db → app → post`.

### Step 7: Verify the deployment

```bash
kubectl -n bito-license get jobs -l app.kubernetes.io/version=<VERSION>
kubectl -n bito-license get pods
kubectl -n bito-license exec deploy/license-server -- license-server status
```

Until you load a key, `status` reports `no key loaded`. That is expected.

### Step 8: Activate the license

```bash
kubectl -n bito-license exec deploy/license-server -- license-server request
```

Send the activation code (the line starting with `BITOACT1.`) to your Bito contact or to [support@bito.ai](mailto:support@bito.ai). Save the license key Bito returns as `~/key.txt`, outside your Git repository, and check it:

```bash
kubectl -n bito-license exec -i deploy/license-server -- license-server validate - < ~/key.txt
```

The check lists the products the key covers, for example `ai-architect, code-review-agent`.

Then load it into Secret `license-server-license`, key `license-key`:

- **AWS Secrets Manager:** set the property `license-key` of your secret to the key, then bring it into the cluster at once (the operator otherwise syncs only every hour):

  ```bash
  kubectl -n bito-license annotate externalsecret license-server-license force-sync="$(date +%s)" --overwrite
  ```

- **Secrets you created:** write the Secret again with the key, as the [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md#load-the-key) shows.

The server reads the Secret only when it starts. Restart it **after** the Secret holds the key, then delete `~/key.txt`:

```bash
kubectl -n bito-license rollout restart deployment/license-server
```

For the full steps of each stage, see the [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md).

* * *

<!-- Connecting products -->

## 4. Connecting Code Review Agent and AI Architect

Each install that uses this server needs the server's URL, your workspace ID, and a Bito access key whose hash is in `access-key-hashes`. Every install uses one slot of the license's install limit.

The URL is your ingress's address, `https://<YOUR_HOST>`. An install in the same cluster can use `http://license-server.bito-license.svc.cluster.local:8405` instead.

| Product | How it connects |
|---------|-----------------|
| **Code Review Agent** | Set `licenseWorkspaceId` and `licenseServerUrl` in the overlay's `config.env`, and the access key in the secret as `license-server-access-key`. See [License](https://github.com/gitbito/CodeReviewAgent-Kustomize/blob/main/docs/EKS_DEPLOYMENT_GUIDE.md#license) and [Step 3: Provide secrets](https://github.com/gitbito/CodeReviewAgent-Kustomize/blob/main/docs/EKS_DEPLOYMENT_GUIDE.md#step-3-provide-secrets) in the Code Review Agent guide |
| **AI Architect** (1.10.22 and later) | Installer installs: set `connectivity: offline`, `license_server_url` and `bito_workspace_id` in `install.yaml`, then run `bitoarch license refresh`. Kustomize installs: set `BITO_CONNECTIVITY=offline`, `BITO_LICENSE_SERVER_URL` and `BITO_WORKSPACE_ID` in the overlay's `bitoarch-env-all`, with `bito-api-key` in the secret. See the [AI Architect Kustomize guide](https://github.com/gitbito/ai-architect/blob/main/docs/KUSTOMIZE_EKS_DEPLOYMENT.md) |

> [!NOTE]
> Code Review Agent and AI Architect that share a license server must use the same workspace ID as the server's `LICENSE_SERVER_WORKSPACE_ID`. Over `http://` the access key travels unencrypted, so keep that path inside your network. Over `https://`, the server's certificate must come from a publicly trusted CA: neither product supports a private CA.

The [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md#point-ai-architect-at-the-server) has the full steps for each product, including how to fetch a renewed key.

To free the slot of an install that is gone:

```bash
kubectl -n bito-license exec deploy/license-server -- license-server release <install_id> --reason "<why>"
```

* * *

<!-- Container images -->

## 5. Container images

| Image | Used by |
|-------|---------|
| `docker.io/bitoai/license-server:<VERSION>` | The server, the migrate Job and the post-check Job. Multi-architecture (amd64, arm64) |
| `docker.io/library/mysql:8.4.13` | The bundled MySQL and the preflight Job |

To run them from your own registry, copy both images with their tags and add to your overlay:

```yaml
images:
  - name: docker.io/bitoai/license-server
    newName: <REGISTRY>/bitoai/license-server
  - name: docker.io/library/mysql
    newName: <REGISTRY>/library/mysql
```

* * *

<!-- Upgrading -->

## 6. Upgrading the license server

1. Back up the database, and the Secrets if you created them.
2. Download and unpack the new package next to the old one ([Steps 1–2](#3-installation-instructions)).
3. Change every `bito-license-server-<OLD_VERSION>-<ARCH>` path in your overlay to the new folder.
4. Validate, then run the new package's script:

```bash
deploy/bito-license-server-<VERSION>-<ARCH>/scripts/kustomize-apply.sh deploy/overlays/prod bito-license
kubectl -n bito-license exec deploy/license-server -- license-server version
```

`kubectl apply` removes nothing. Review and delete the older release's Jobs afterwards.

* * *

<!-- Troubleshooting guide -->

## 7. Troubleshooting guide

```bash
# Server state, license and installs
kubectl -n bito-license exec deploy/license-server -- license-server status

# Preflight and post-check results
kubectl -n bito-license logs job/license-server-preflight-<release>
kubectl -n bito-license logs job/license-server-post-check-<release>

# Server logs
kubectl -n bito-license logs deploy/license-server
```

The [EKS deployment guide](docs/EKS_DEPLOYMENT_GUIDE.md) has the validator checks, the troubleshooting table, and backup and restore.

* * *

<!-- Known limitations -->

## 8. Known limitations

| Limitation | What to do |
|------------|------------|
| The package creates no Ingress. The `nginx`, `nginx-tls`, `ingress` and `byo-ingress-*` components ship but are not supported | Route through your own ingress controller or load balancer |
| Internet-facing exposure is not supported, and neither Code Review Agent nor AI Architect can trust a certificate from a private CA on your ingress | Expose the server inside your network, with a certificate from a public CA |
| No Argo CD or Flux examples | Apply with `scripts/kustomize-apply.sh`, or follow the stage order by hand |
| The NetworkPolicy does nothing without NetworkPolicy enforcement | Turn on the VPC CNI's network policy agent, or use a CNI that enforces it |
| The bundled MySQL reads its passwords only on its first start | Do not rotate them in the Secret; keep them with the backups |
| No scripted backup or restore on Kubernetes | Use the commands in the guide's [Back up and restore](docs/EKS_DEPLOYMENT_GUIDE.md#back-up-and-restore) |
| The validator does not detect the guide's placeholders | Run the placeholder search in [Step 5](#step-5-validate-the-overlay) and read the warnings |

* * *

<!-- Support & contact -->

## 9. Support & contact

For help, email us at **[support@bito.ai](mailto:support@bito.ai)**.

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->

[bito-shield]: https://img.shields.io/badge/Visit%20bito.ai-black.svg?style=for-the-badge&colorB=%232baaff
[bito-url]: https://bito.ai/
[issues-shield]: https://img.shields.io/github/issues/gitbito/bito-license-kustomize.svg?style=for-the-badge
[issues-url]: https://github.com/gitbito/bito-license-kustomize/issues
