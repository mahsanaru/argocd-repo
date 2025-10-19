# sample Helm Charts

This repository contains the configuration for deploying and managing Kubernetes applications using ArgoCD, Helm, and Kustomize. The structure is organized to support multiple environments (`dev`, `prod`) with custom Helm charts and Kustomize configurations.

## Repository Structure

```yaml
sample-helmcharts/
├── bootstrap/
│   ├── argocd/
│   │   ├── argocd-app.yaml                     # Application to manage ArgoCD itself
│   │   ├── values.yaml                         # ArgoCD Helm chart values
│   │   └── install-argocd.sh                   # Script to install ArgoCD via Helm
│   ├── dev/
│   │   └── root-app.yaml                       # App of Apps for dev environment
│   └── prod/
│       └── root-app.yaml                       # App of Apps for prod environment
├── helm-charts/
│   ├── alloy/
│   │   ├── dev/
│   │   │   └── alloy-password.yaml             # Alloy secret for dev
│   │   └── prod/
│   │       └── alloy-password.yaml             # Alloy secret for prod
│   ├── sample-backend/
│   │   ├── Chart.yaml                          # Backend Helm chart
│   │   ├── secret.yaml                         # Backend secret
│   │   ├── templates/                          # Backend templates
│   │   └── values.yaml                         # Backend Helm values
│   ├── sample-website/
│   │   ├── Chart.yaml                          # Website Helm chart
│   │   ├── templates/                          # Website templates
│   │   └── values.yaml                         # Website Helm values
│   ├── postgres/
│   │   ├── dev/
│   │   │   └── postgres-password.yaml          # Postgres secret for dev
│   └── wordpress/
│       ├── dev/
│       │   ├── referencegrant.yaml             # ReferenceGrant for Wordpress
│       │   ├── wordpress-db-password.yaml      # Wordpress DB secret
│       │   └── wordpress-password.yaml         # Wordpress secret
│       └── prod/
│           ├── wordpress-db-password.yaml      # Wordpress DB secret for prod
│           └── wordpress-password.yaml         # Wordpress secret for prod
├── clusters/
│   ├── dev/
│   │   ├── alloy-apps.yaml                     # ArgoCD Application for alloy
│   │   ├── alloy-values.yaml                   # Alloy Helm values
│   │   ├── backend-app.yaml                    # ArgoCD Application for sample-backend
│   │   ├── backend-values.yaml                 # Backend Helm values
│   │   ├── cert-manager-app.yaml               # ArgoCD Application for cert-manager
│   │   ├── cert-manager-values.yaml            # Cert-manager Helm values
│   │   ├── external-secret-app.yaml            # ArgoCD Application for external-secret
│   │   ├── gateways-app.yaml                   # ArgoCD Application for gateways
│   │   ├── metabase-app.yaml                   # ArgoCD Application for metabase
│   │   ├── metabase-values.yaml                # Metabase Helm values
│   │   ├── postgres-app.yaml                   # ArgoCD Application for postgres
│   │   ├── postgres-values.yaml                # Postgres Helm values
│   │   ├── secret-app.yaml                     # ArgoCD Application for secrets
│   │   ├── website-app.yaml                    # ArgoCD Application for sample-website
│   │   ├── website-values.yaml                 # Website Helm values
│   │   ├── wordpress-app.yaml                  # ArgoCD Application for wordpress
│   │   └── wordpress-values.yaml               # Wordpress Helm values
│   └── prod/
│       ├── alloy-apps.yaml                     # ArgoCD Application for alloy
│       ├── alloy-values.yaml                   # Alloy Helm values
│       ├── backend-app.yaml                    # ArgoCD Application for sample-backend
│       ├── backend-values.yaml                 # Backend Helm values
│       ├── cert-manager-app.yaml               # ArgoCD Application for cert-manager
│       ├── cert-manager-values.yaml            # Cert-manager Helm values
│       ├── cloudnativepg-app.yaml              # ArgoCD Application for cloudnativepg
│       ├── cloudnativepg-values.yaml           # Cloudnativepg Helm values
│       ├── external-secret-app.yaml            # ArgoCD Application for external-secret
│       ├── gateways-app.yaml                   # ArgoCD Application for gateways
│       ├── secret-app.yaml                     # ArgoCD Application for secrets
│       ├── website-app.yaml                    # ArgoCD Application for sample-website
│       ├── website-values.yaml                 # Website Helm values
│       ├── wordpress-app.yaml                  # ArgoCD Application for wordpress
│       └── wordpress-values.yaml               # Wordpress Helm values
├── kustomize/
│   ├── cert-manager/
│   │   ├── dev/
│   │   │   ├── cert-manager/
│   │   │   │   ├── cluster-issuer.yaml         # Cert-manager cluster issuer
│   │   │   │   └── secret.yaml                 # Cert-manager secret
│   │   │   └── kustomization.yaml              # Kustomize config for cert-manager
│   │   └── prod/
│   │       ├── cert-manager/
│   │       │   ├── cluster-issuer.yaml         # Cert-manager cluster issuer
│   │       │   └── secret.yaml                 # Cert-manager secret
│   │       └── kustomization.yaml              # Kustomize config for cert-manager
│   ├── gateways/
│   │   ├── dev/
│   │   │   ├── gateways/
│   │   │   │   ├── certificate.yaml            # Gateway certificate
│   │   │   │   └── gateway.yaml                # Gateway configuration
│   │   │   └── kustomization.yaml              # Kustomize config for gateways
│   │   └── prod/
│   │       ├── gateways/
│   │       │   ├── certificate.yaml            # Gateway certificate
│   │       │   └── gateway.yaml                # Gateway configuration
│   │       └── kustomization.yaml              # Kustomize config for gateways
│   ├── postgres/
│   │   └── prod/
│   │       ├── kustomization.yaml              # Kustomize config for postgres
│   │       └── postgres/
│   │           ├── backupschedule.yaml         # Postgres backup schedule
│   │           ├── cluster.yaml                # Postgres cluster configuration
│   │           ├── objectstore.yaml            # Object store configuration
│   │           ├── plugin-barman-cloud.yaml    # Barman cloud plugin
│   │           ├── postgres-password.yaml      # Postgres secret
│   │           └── s3-backup-cred.yaml         # S3 backup credentials
│   └── secrets/
│       ├── dev/
│       │   ├── argocd/
│       │   │   ├── backend-repo.yaml           # Secret for backend repository
│       │   │   ├── secretstore.yaml            # SecretStore configuration
│       │   │   ├── website-repo.yaml           # Secret for website repository
│       │   │   └── argocd-github-app-creds.yaml # GitHub App credentials secret for ArgoCD (with label `app: argocd`)
│       │   └── kustomization.yaml              # Kustomize config for secrets
│       └── prod/
│           ├── argocd/
│           │   ├── backend-repo.yaml           # Secret for backend repository
│           │   ├── secretstore.yaml            # SecretStore configuration
│           │   └── website-repo.yaml           # Secret for website repository
│           └── kustomization.yaml              # Kustomize config for secrets
└── README.md                                       # Project documentation

```

## Installation Instructions

### 1. Install ArgoCD
To set up ArgoCD in your Kubernetes cluster, run the following commands:

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd --create-namespace -f bootstrap/argocd/values.yaml
```

This will install ArgoCD in the `argocd` namespace using the values defined in `bootstrap/argocd/values.yaml`.

### 2. Create GitHub App Credentials Secret
To allow ArgoCD to access the GitHub repository, create a secret with the GitHub App credentials:

```bash
kubectl create secret generic argocd-github-app-creds -n argocd \
  --from-literal=url=https://github.com/mahsanaru/argocd-repo.git \
  --from-file=githubAppPrivateKey=<githubAppPrivateKey> \
  --from-literal=githubAppID=<AppID> \
  --from-literal=githubAppInstallationID=<InstallationID> \
  --from-literal=project=default  \
   && kubectl label secret argocd-github-app-creds -n argocd "argocd.argoproj.io/secret-type=repository"
```

Ensure the `githubAppPrivateKey` file is accessible at the specified path and securely managed.

### 3. Set Up External Secrets Operator
This repository uses the [External Secrets Operator](https://external-secrets.io/) to manage secrets, integrating with AWS Secrets Manager for secure secret retrieval.

#### Create AWS Secrets Manager Secret
To enable the External Secrets Operator to access AWS Secrets Manager, create a secret in the `external-secrets` namespace with your AWS credentials:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: aws-secret
  namespace: external-secrets
data:
  access-key: <base64-encoded-access-key>
  secret-access-key: <base64-encoded-secret-access-key>
type: Opaque
```

Replace `<base64-encoded-access-key>` and `<base64-encoded-secret-access-key>` with your base64-encoded AWS access key and secret access key, respectively. You can encode them using:

```bash
echo -n 'your-access-key' | base64
echo -n 'your-secret-access-key' | base64
```

Apply the secret:

```bash
kubectl apply -f <path-to-aws-secret.yaml> 
```

### 4. Apply App of Apps
After installing ArgoCD, apply the "App of Apps" configuration to deploy applications for the desired environment:

- For the `dev` environment:
  ```bash
  kubectl apply -f bootstrap/dev/root-app.yaml
  ```

- For the `production` environment:
  ```bash
  kubectl apply -f bootstrap/prod/root-app.yaml
  ```

The `root-app.yaml` files orchestrate the deployment of all applications defined in the `clusters/dev/` or `clusters/prod/` directories.

#### Sample YAML for Database Restoration
This repository uses [CloudNativePG](https://cloudnative-pg.io/) to manage PostgreSQL databases. To restore a database from a backup stored in an S3-compatible object store, you can use the following sample `Cluster` configuration. This YAML defines a new PostgreSQL cluster (`cluster-restore`) that restores data from a specified backup.

Create a file (e.g., `restore-cluster.yaml`) with the following content 

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: cluster-restore
  namespace: cnpg-system
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:17.5
  storage:
    size: 10Gi
  superuserSecret:
    name: postgres-secret
  bootstrap:
    recovery:
      source: origin
      owner: example-prod
  externalClusters:
    - name: origin
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: s3-bucket-store # Name of the S3 bucket or object store containing the backups
          serverName: sample # Name of the source cluster to restore from
        enabled: true
        isWALArchiver: false
```

#### Important Notes
**CloudNativePG Operator Restart**: When installing CloudNativePG for the first time, restart the operator after installation to ensure the Barman Cloud plugin is properly initialized and takes effect. This step is critical for enabling backup and restore functionalities.
**External Secrets Operator Sync**: The External Secrets Operator refreshes secrets from AWS Secrets Manager every 24 hours by default. If secrets are updated in AWS Secrets Manager, the changes will not be immediately applied to the Kubernetes cluster. To apply updated secrets immediately:

1. **Manually Sync Secrets**: Trigger a sync for the relevant ExternalSecret resource by annotating it.

2. **Restart Affected Pods**: After syncing, restart the pods that rely on the updated secrets to ensure they pick up the new values. 

