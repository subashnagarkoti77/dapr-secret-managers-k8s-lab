# Dapr Secret Management on Kubernetes: Vaultwarden, HashiCorp Vault & AWS Secrets Manager

A hands-on Kubernetes (`kind`) implementation demonstrating how **Dapr (Distributed Application Runtime)** decouples applications and AI agent runtimes from vendor-specific secret manager SDKs.

This repository covers three real-world secret store patterns—from a self-hosted local lab to production-grade tokenless cloud/enterprise setups—while keeping application code unchanged:

1. **Vaultwarden (Self-Hosted / Local Lab):** Bridged via Caddy HTTPS Proxy + `bitwarden-cli` + External Secrets Operator (ESO) + Dapr `secretstores.kubernetes`.
2. **HashiCorp Vault (Production / Multi-Cloud):** Direct Dapr integration (`secretstores.hashicorp.vault`) using OIDC-style **Kubernetes ServiceAccount JWTs** and in-memory secret injection into a Python agent runtime.
3. **AWS Secrets Manager (Production / AWS EKS):** Direct Dapr integration (`secretstores.aws.secretmanager`) using **EKS IRSA (IAM Roles for Service Accounts)**.

---

## High-Level Concept: Swappable Secret Backends

Your application or agent always calls its local Dapr sidecar (`localhost:3500` / Dapr SDK). Switching secret managers only requires swapping the Dapr `Component` YAML—no application code changes required.

```mermaid
flowchart LR
    App["Application / Python Agent<br/>(DaprClient.get_secret)"] -->|localhost:3500| Dapr["Dapr Sidecar (daprd)"]

    Dapr -.->|Option 1: Lab / Self-Hosted| K8s["K8s Secrets<br/>(Synced from Vaultwarden via ESO)"]
    Dapr -.->|Option 2: Prod / Multi-Cloud| Vault["HashiCorp Vault<br/>(Native K8s JWT Auth)"]
    Dapr -.->|Option 3: Prod / AWS EKS| AWS["AWS Secrets Manager<br/>(Native EKS IRSA)"]
```

---

## Comparison of Secret Manager Options

| Feature | Option 1: Vaultwarden (Lab) | Option 2: HashiCorp Vault (Prod) | Option 3: AWS Secrets Manager (Prod) |
| :--- | :--- | :--- | :--- |
| **Dapr Component** | `secretstores.kubernetes` (via ESO) | `secretstores.hashicorp.vault` | `secretstores.aws.secretmanager` |
| **Bridge Required?** | Yes (Caddy + `bitwarden-cli` + ESO) | No (Direct sidecar connection) | No (Direct sidecar connection) |
| **Secrets Stored in K8s?** | Yes (synced to K8s Secrets) | No (fetched directly into RAM) | No (fetched directly into RAM) |
| **Authentication** | Static credentials in K8s Secret | Kubernetes ServiceAccount JWT (`TokenReview`) | AWS EKS IRSA (OIDC -> AWS STS) |
| **Secret Rotation** | Restart `bitwarden-cli` + ESO polling | Native dynamic secrets & TTL leases | Automated rotation via AWS Lambda |
| **Best For** | Local dev, homelabs, learning | Enterprise K8s, on-prem, multi-cloud | Production workloads on Amazon EKS |

---

## Architecture & Sequential Flows

### Option 1: Vaultwarden + Caddy + ESO + Dapr

Because Vaultwarden implements the Bitwarden Password Manager API (not Bitwarden Secrets Manager), External Secrets Operator polls a local `bw serve` pod over a webhook and syncs items into standard Kubernetes Secrets for Dapr to read.

```mermaid
flowchart LR
    subgraph Docker["Docker (kind network)"]
        VW["Vaultwarden<br/>HTTP :80"]
        Caddy["Caddy Proxy (vw-https)<br/>HTTPS :8443"]
        Caddy --> VW
    end

    subgraph K8s["kind Kubernetes Cluster"]
        BW["bitwarden-cli Pod<br/>(bw serve :8087)"]
        ESO["External Secrets Operator<br/>(Webhook ClusterSecretStore)"]
        Secret["Kubernetes Secret<br/>(vw-app-secret)"]
        subgraph Pod["App Pod (dapr-test-app)"]
            Dapr["Dapr Sidecar<br/>(:3500)"]
            App["App Container"]
            App <-->|HTTP localhost| Dapr
        end
        BW -->|HTTPS + Self-Signed TLS| Caddy
        ESO -->|Poll Webhook /object/item/UUID| BW
        ESO -->|Creates / Updates| Secret
        Dapr -->|Reads via secretstores.kubernetes| Secret
    end
```

---

### Option 2: HashiCorp Vault + Kubernetes JWT Auth + Python Agent Runtime

In production mode, Vault runs with persistent storage and `vaultAuthMethod: kubernetes`. Two short-lived tokens work together: Kubernetes rotates the pod's ServiceAccount JWT, and Dapr exchanges it for a cached, least-privilege Vault token (`ttl=1h`). The Python agent pulls secrets directly into RAM—never touching `os.environ` or disk.

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agent Runtime (agent.py)
    participant Dapr as Dapr Sidecar (daprd :3500)
    participant Vault as HashiCorp Vault (:8200)
    participant K8s as Kubernetes API (TokenReview)

    rect rgb(240, 249, 255)
        Note over Dapr,K8s: Phase 1 — Pod Startup & OIDC-Style ServiceAccount JWT Auth
        K8s->>Dapr: Mounts short-lived SA JWT (/var/run/secrets/.../token)
        Dapr->>Vault: POST /v1/auth/kubernetes/login (role: dapr-app-role, jwt)
        Vault->>K8s: TokenReview API: Verify JWT signature & claims
        K8s-->>Vault: Valid (sub: system:serviceaccount:default:dapr-app-sa)
        Vault-->>Dapr: Issues short-lived Vault Token (ttl=1h, policy: dapr-app-policy)
    end

    rect rgb(240, 253, 244)
        Note over Agent,Vault: Phase 2 — Runtime Secret Fetch & In-Memory Injection
        Agent->>Dapr: DaprClient.get_secret("vault-secret-store", "agent-secrets")
        Dapr->>Vault: GET /v1/secret/data/agent-secrets (X-Vault-Token)
        Vault-->>Dapr: Returns JSON {llm_api_key, tool_api_key}
        Dapr-->>Agent: Returns resp.secret dict over 127.0.0.1 loopback
        Note over Agent: Injects keys into LLMClient & WeatherTool in RAM only<br/>(os.environ remains empty)
    end
```

---

### Option 3: AWS Secrets Manager + EKS IRSA + Dapr

On Amazon EKS, Dapr authenticates without static AWS access keys by exchanging the pod's OIDC ServiceAccount JWT with AWS STS for temporary IAM credentials.

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agent Runtime (agent.py)
    participant Dapr as Dapr Sidecar (daprd :3500)
    participant STS as AWS STS (OIDC Federation)
    participant ASM as AWS Secrets Manager

    Note over Dapr: Pod ServiceAccount annotated with [eks.amazonaws.com/role-arn](https://eks.amazonaws.com/role-arn)
    Agent->>Dapr: DaprClient.get_secret("vault-secret-store", "prod/agent-secrets")
    Dapr->>STS: AssumeRoleWithWebIdentity (K8s OIDC JWT)
    STS-->>Dapr: Temporary AWS Credentials (cached & auto-refreshed)
    Dapr->>ASM: GetSecretValue ("prod/agent-secrets")
    ASM-->>Dapr: Returns JSON secret payload
    Dapr-->>Agent: Returns resp.secret dict over 127.0.0.1 loopback
```

---

## Prerequisites

* **Docker** (running)
* **kind**
* **kubectl**
* **Helm v3**

---

## Quick Start

### 0. Create the `kind` Cluster & Install Dapr

```bash
kind create cluster --name dapr-cluster

helm repo add dapr [https://dapr.github.io/helm-charts/](https://dapr.github.io/helm-charts/)
helm repo update

helm upgrade --install dapr dapr/dapr \
  --namespace dapr-system \
  --create-namespace \
  --wait
```

---

### Option 1: Run Vaultwarden + ESO + Dapr

1. **Start Vaultwarden and Caddy HTTPS Proxy on the `kind` network:**
   ```bash
   docker run -d --name vaultwarden -v /vw-data/:/data/ -p 80:80 vaultwarden/server:latest
   docker network connect kind vaultwarden

   docker run -d --name vw-https --network kind -p 8443:8443 caddy:latest \
     sh -c 'printf "https://localhost:8443, https://vw-https:8443 {\n  tls internal\n  reverse_proxy http://vaultwarden:80\n}\n" > /etc/caddy/Caddyfile && caddy run --config /etc/caddy/Caddyfile'
   ```
   Open `https://localhost:8443`, create an account, add a **Login** item, and copy its `itemId` UUID from the URL.

2. **Install External Secrets Operator:**
   ```bash
   helm repo add external-secrets [https://charts.external-secrets.io](https://charts.external-secrets.io)
   helm repo update
   helm install external-secrets external-secrets/external-secrets \
     --namespace external-secrets --create-namespace --set installCRDs=true
   ```

3. **Create credentials and deploy `bitwarden-cli`, ESO resources, and Dapr test app:**
   ```bash
   kubectl create namespace bitwarden
   kubectl create secret generic bitwarden-cli-creds --namespace bitwarden \
     --from-literal=BW_HOST="https://vw-https:8443" \
     --from-literal=BW_USER="your-email@example.com" \
     --from-literal=BW_PASSWORD="your-master-password" \
     --from-literal=NODE_TLS_REJECT_UNAUTHORIZED="0"

   kubectl apply -f 01-vaultwarden-eso/bitwarden-cli.yaml
   kubectl apply -f 01-vaultwarden-eso/vaultwarden-store.yaml
   # Update YOUR_ITEM_UUID in sync-vaultwarden-secret.yaml before applying
   kubectl apply -f 01-vaultwarden-eso/sync-vaultwarden-secret.yaml
   kubectl apply -f 01-vaultwarden-eso/dapr-k8s-secretstore.yaml
   kubectl apply -f 01-vaultwarden-eso/test-app.yaml
   ```

4. **Test via Dapr:**
   ```bash
   kubectl exec deploy/dapr-test-app -c app -- \
     curl -s http://localhost:3500/v1.0/secrets/my-secret-store/vw-app-secret
   ```

---

### Option 2: Run HashiCorp Vault (Persistent + K8s Auth) + Python Agent

1. **Install, initialize, and unseal HashiCorp Vault:**
   ```bash
   helm repo add hashicorp [https://helm.releases.hashicorp.com](https://helm.releases.hashicorp.com)
   helm repo update
   helm install vault hashicorp/vault --namespace vault --create-namespace

   # Initialize (save the printed Unseal Key 1 and Initial Root Token)
   kubectl exec -n vault vault-0 -- vault operator init -key-shares=1 -key-threshold=1
   kubectl exec -n vault vault-0 -- vault operator unseal <UNSEAL_KEY_1>
   ```

2. **Configure KV v2, agent secrets, policy, and Kubernetes Auth via Job:**
   ```bash
   kubectl create secret generic vault-root-token --namespace vault \
     --from-literal=token="<INITIAL_ROOT_TOKEN>"

   kubectl apply -f 02-hashicorp-vault-agent/vault-config-job.yaml
   kubectl delete secret vault-root-token -n vault
   ```

3. **Deploy Dapr Vault Component, ServiceAccount, and Python Agent:**
   ```bash
   kubectl create serviceaccount dapr-app-sa -n default
   kubectl apply -f 02-hashicorp-vault-agent/dapr-vault-secretstore.yaml
   kubectl apply -f 02-hashicorp-vault-agent/agent-code.yaml
   kubectl apply -f 02-hashicorp-vault-agent/agent-deploy.yaml
   ```

4. **Verify in-memory secret injection in agent logs:**
   ```bash
   kubectl logs -l app=simple-agent -c agent -f
   ```
   Expected output confirms `os.environ` is `None` while the agent's `LLMClient` and `WeatherTool` authenticate in memory using keys pulled from Vault via Dapr.

---

### Option 3: Production Deployment on AWS EKS (AWS Secrets Manager)

1. Attach an IAM Role with `secretsmanager:GetSecretValue` to your EKS ServiceAccount (`eks.amazonaws.com/role-arn`).
2. Swap the Dapr component to `03-aws-secrets-manager/dapr-aws-secretstore.yaml` (omitting `accessKey` and `secretKey` so Dapr uses IRSA automatically):
   ```bash
   kubectl apply -f 03-aws-secrets-manager/dapr-aws-secretstore.yaml
   ```
3. Your Python agent continues calling `DaprClient().get_secret()` with zero code changes.

---

## Teardown / Cleanup

```bash
kind delete cluster --name dapr-cluster
docker rm -f vw-https vaultwarden
```
