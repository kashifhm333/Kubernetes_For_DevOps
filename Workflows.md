# Kubernetes Security Workflows: RBAC, TLS Client Certificates, and External Secrets

A hands-on guide to three important Kubernetes security workflows:

1.  **RBAC with a ServiceAccount** --- authorize an application running
    inside Kubernetes.
2.  **RBAC with a TLS client certificate** --- authenticate a human or
    external client, then authorize it with RBAC.
3.  **External Secrets Operator (ESO)** --- synchronize secrets from AWS
    Secrets Manager into Kubernetes Secrets and consume them in an
    application.

The goal is to understand not only the YAML, but also the order of
operations, the responsibility of each resource, how to verify the
result, and how to troubleshoot failures.

------------------------------------------------------------------------

## Table of contents

-   [1. The mental model](#1-the-mental-model)
-   [2. Prerequisites](#2-prerequisites)
-   [3. Workflow A --- RBAC with a
    ServiceAccount](#3-workflow-a--rbac-with-a-serviceaccount)
-   [4. Workflow B --- RBAC with a TLS client
    certificate](#4-workflow-b--rbac-with-a-tls-client-certificate)
-   [5. Workflow C --- External Secrets Operator with AWS Secrets
    Manager](#5-workflow-c--external-secrets-operator-with-aws-secrets-manager)
-   [6. SecretStore vs
    ClusterSecretStore](#6-secretstore-vs-clustersecretstore)
-   [7. Related workflow --- HTTPS for an
    application](#7-related-workflow--https-for-an-application)
-   [8. Common troubleshooting](#8-common-troubleshooting)
-   [9. Security and production notes](#9-security-and-production-notes)
-   [10. Cleanup](#10-cleanup)
-   [11. Workflow revision sheet](#11-workflow-revision-sheet)
-   [12. Practice exercises](#12-practice-exercises)
-   [13. Official documentation](#13-official-documentation)

------------------------------------------------------------------------

# 1. The mental model

Before writing YAML, separate three concepts:

  --------------------------------------------------------------------------------
  Concept                 Question it answers     Kubernetes example
  ----------------------- ----------------------- --------------------------------
  Authentication          Who are you?            ServiceAccount token or X.509
                                                  client certificate

  Authorization           What are you allowed to Role/ClusterRole and
                          do?                     RoleBinding/ClusterRoleBinding

  Secret management       Where do sensitive      External Secrets Operator and
                          values come from and    Kubernetes Secret
                          how are they delivered? 
  --------------------------------------------------------------------------------

**Important:** ServiceAccounts and TLS client certificates are not two
different RBAC systems. They are different ways to establish an
identity. RBAC authorizes that identity afterward.

## 1.1 RBAC at a glance

``` text
IDENTITY
  |
  +-- ServiceAccount (usually for a Pod/workload)
  |
  +-- X.509 client certificate (often for a human/client)
  |
  v
AUTHENTICATION
  |
  v
RBAC AUTHORIZATION
  |
  +-- Role or ClusterRole: defines permissions
  |
  +-- RoleBinding or ClusterRoleBinding: grants those permissions
  |
  v
Kubernetes API request is allowed or denied
```

## 1.2 External Secrets at a glance

``` text
AWS Secrets Manager
        |
        | authenticated AWS API request
        v
External Secrets Operator (ESO)
        |
        | reads SecretStore + ExternalSecret
        v
Kubernetes Secret
        |
        | env vars or mounted volume
        v
Application Pod
```

ESO is a controller. It repeatedly reconciles the desired state
described by an `ExternalSecret` and synchronizes the resulting
Kubernetes Secret.

------------------------------------------------------------------------

# 2. Prerequisites

## 2.1 Local tools

You should have:

-   A working Kubernetes cluster (kind, minikube, EKS, or another
    cluster).
-   `kubectl`.
-   OpenSSL for the certificate exercise.
-   Helm for installing External Secrets Operator.
-   AWS CLI configured for the AWS setup.
-   An AWS account and permission to create IAM resources and Secrets
    Manager secrets for the ESO exercise.

Check your cluster:

``` bash
kubectl version
kubectl cluster-info
kubectl get nodes
kubectl config current-context
```

Check other tools:

``` bash
openssl version
helm version
aws --version
```

**AWS note:** The External Secrets section uses EKS Pod Identity as the
recommended example. It is not directly usable on a local kind cluster
without an alternative AWS credential mechanism. The Kubernetes RBAC and
certificate exercises can be practised on a local cluster, subject to
cluster configuration and permissions.

## 2.2 Suggested working directory

``` bash
mkdir -p kubernetes-security-workflows/{rbac-serviceaccount,rbac-certificate,external-secrets}
cd kubernetes-security-workflows
```

Keep private keys and real secret values outside Git. Add sensitive
files to `.gitignore`:

``` gitignore
*.key
*.crt
*.csr
*.pem
.env
```

Do not commit real credentials, private keys, or decoded Kubernetes
Secret values.

------------------------------------------------------------------------

# 3. Workflow A --- RBAC with a ServiceAccount

## Scenario

An application runs in the `dev` namespace. It needs to list and read
Pods in that namespace. It must not be able to delete Pods.

## Workflow order

``` text
Namespace
   |
ServiceAccount
   |
Role (permissions)
   |
RoleBinding (connects identity to permissions)
   |
Pod (uses the ServiceAccount)
   |
Verify permissions
```

A Role defines permissions; it does not identify the workload. A
RoleBinding connects a subject (the ServiceAccount) to a Role.

## Step 1 --- Create a namespace and ServiceAccount

Create `rbac-serviceaccount/01-serviceaccount.yaml`:

``` yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: dev
```

Apply:

``` bash
kubectl apply -f rbac-serviceaccount/01-serviceaccount.yaml
kubectl get serviceaccounts -n dev
```

Expected ServiceAccount:

``` text
NAME      SECRETS   AGE
default   ...       ...
app-sa    ...       ...
```

The `default` ServiceAccount exists automatically in each namespace. We
create `app-sa` to give this workload a dedicated identity.

## Step 2 --- Create a Role

Create `rbac-serviceaccount/02-role.yaml`:

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Apply and inspect:

``` bash
kubectl apply -f rbac-serviceaccount/02-role.yaml
kubectl describe role pod-reader -n dev
```

Understand the rule:

  Field                   Meaning
  ----------------------- -----------------------------------
  `apiGroups: [""]`       Pods belong to the core API group
  `resources: ["pods"]`   The rule applies to Pods
  `verbs`                 The permitted operations

Common verbs include `get`, `list`, `watch`, `create`, `update`,
`patch`, and `delete`.

A Role is namespace-scoped. It grants permissions only in the namespace
where it is defined.

## Step 3 --- Bind the Role to the ServiceAccount

Create `rbac-serviceaccount/03-rolebinding.yaml`:

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-pod-reader
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: app-sa
    namespace: dev
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

Apply:

``` bash
kubectl apply -f rbac-serviceaccount/03-rolebinding.yaml
kubectl describe rolebinding app-pod-reader -n dev
```

Remember:

-   `subjects` answers: **Who receives the permissions?**
-   `roleRef` answers: **Which Role or ClusterRole supplies the
    permissions?**

The RoleBinding and the Role are in the `dev` namespace in this example.

## Step 4 --- Assign the ServiceAccount to a Pod

Create `rbac-serviceaccount/04-pod.yaml`:

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
  namespace: dev
  labels:
    app: rbac-test
spec:
  serviceAccountName: app-sa
  containers:
    - name: nginx
      image: nginx:1.29
```

Apply and check:

``` bash
kubectl apply -f rbac-serviceaccount/04-pod.yaml
kubectl get pod test-pod -n dev
kubectl describe pod test-pod -n dev
```

The important field is:

``` yaml
serviceAccountName: app-sa
```

It tells Kubernetes which ServiceAccount identity the Pod uses when it
authenticates to the Kubernetes API.

Modern Kubernetes normally provides a short-lived, projected
ServiceAccount token to a Pod when token automounting is enabled. The
token is rotated by Kubernetes. Do not assume that every ServiceAccount
has a manually created long-lived Secret token.

If an application does not need to call the Kubernetes API, consider
disabling token mounting for that workload:

``` yaml
spec:
  automountServiceAccountToken: false
```

## Step 5 --- Verify authorization

Check whether the ServiceAccount can list Pods:

``` bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:dev:app-sa \
  -n dev
```

Expected:

``` text
yes
```

Check whether it can delete Pods:

``` bash
kubectl auth can-i delete pods \
  --as=system:serviceaccount:dev:app-sa \
  -n dev
```

Expected:

``` text
no
```

Check more permissions:

``` bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:dev:app-sa -n dev

kubectl auth can-i create deployments.apps \
  --as=system:serviceaccount:dev:app-sa -n dev

kubectl auth can-i get secrets \
  --as=system:serviceaccount:dev:app-sa -n dev
```

**Important:** `kubectl auth can-i --as=...` impersonates the identity.
The account running the command must itself be allowed to impersonate
that ServiceAccount. A successful impersonation test checks
authorization rules, but it does not prove that the Pod's token or
application code is working end-to-end.

## ServiceAccount workflow recap

``` text
1. Create ServiceAccount
2. Create Role
3. Create RoleBinding
4. Set serviceAccountName in the Pod/Deployment
5. Verify using kubectl auth can-i
```

------------------------------------------------------------------------

# 4. Workflow B --- RBAC with a TLS client certificate

## Scenario

A human developer named `kashif` needs read-only access to Pods in the
`dev` namespace using an X.509 client certificate.

Kubernetes does not have a built-in namespaced `User` resource that you
create with YAML. The API server authenticates the client certificate
and derives the username from its subject. For this example, the
certificate Common Name (CN) will be `kashif`.

## Workflow order

``` text
Generate private key
        |
Generate Certificate Signing Request (CSR)
        |
Submit CSR to Kubernetes
        |
Approve CSR (if authorized and appropriate)
        |
Retrieve signed certificate
        |
Create Role + RoleBinding for User "kashif"
        |
Configure kubeconfig with certificate and key
        |
Test access
```

### Before starting: understand the CA

A client certificate is trusted only if the API server trusts the
Certificate Authority (CA) that issued it. In the Kubernetes CSR
workflow below, the cluster's configured signer handles the signing
process. The CSR must be approved by an authorized administrator, and
the signer must be configured and available.

Do not copy a CA private key out of a production control plane. Do not
approve unknown CSRs without checking the requester, subject, usages,
and intended access.

## Step 1 --- Generate a private key

From the `rbac-certificate` directory:

``` bash
cd rbac-certificate
openssl genrsa -out kashif.key 2048
```

The private key must remain private. It should never be uploaded to the
Kubernetes CSR object.

## Step 2 --- Generate a CSR

``` bash
openssl req -new \
  -key kashif.key \
  -out kashif.csr \
  -subj "/CN=kashif"
```

The Common Name (`CN`) is the username the API server will derive from
this certificate. Optional organization (`O`) values can be used to
express group membership, but only add groups deliberately and
understand their permissions.

Inspect the request:

``` bash
openssl req -in kashif.csr -noout -subject -text
```

## Step 3 --- Base64-encode the CSR

``` bash
base64 -w 0 kashif.csr
```

Copy the output. The CSR is not secret in the same way as the private
key, but it should still be handled carefully.

## Step 4 --- Create a Kubernetes CSR resource

Create `05-csr.yaml`. Replace the placeholder with the actual Base64
output from the previous command:

``` yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: kashif-csr
spec:
  request: REPLACE_WITH_BASE64_ENCODED_CSR
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages:
    - client auth
```

Apply:

``` bash
kubectl apply -f 05-csr.yaml
kubectl get csr
kubectl describe csr kashif-csr
```

`expirationSeconds` is a requested certificate lifetime. The signer may
enforce its own limits.

## Step 5 --- Approve the CSR

First inspect the CSR:

``` bash
kubectl describe csr kashif-csr
```

If you are the authorized administrator and have verified that the
request is legitimate:

``` bash
kubectl certificate approve kashif-csr
```

Check its status:

``` bash
kubectl get csr kashif-csr
```

A CSR may remain pending or fail if the signer is unavailable, the
request is invalid, or approval is not granted.

## Step 6 --- Retrieve the signed certificate

``` bash
kubectl get csr kashif-csr \
  -o jsonpath='{.status.certificate}' \
  | base64 -d > kashif.crt
```

Check the certificate:

``` bash
openssl x509 -in kashif.crt -noout -subject -issuer -dates
```

You now have:

``` text
kashif.key   # Private key generated by the client
kashif.csr   # Certificate Signing Request
kashif.crt   # Signed client certificate
```

The CSR object contains the request, not the client's private key.

## Step 7 --- Create the Role and RoleBinding

The Role is the same kind of permission definition used in the
ServiceAccount workflow. The subject changes from `ServiceAccount` to
`User`.

Create `06-user-rbac.yaml`:

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: kashif-pod-reader
  namespace: dev
subjects:
  - kind: User
    name: kashif
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply:

``` bash
kubectl apply -f 06-user-rbac.yaml
```

The `subjects` name must match the username authenticated by the
certificate. In this example, that is the certificate's `CN=kashif`.

## Step 8 --- Configure kubeconfig

First, identify the current cluster name and context:

``` bash
kubectl config get-clusters
kubectl config get-contexts
kubectl config view --minify
```

Obtain the API server endpoint and the trusted cluster CA certificate
from your administrator or the current kubeconfig. For a kubeconfig that
embeds the CA, you can extract it from the current context:

``` bash
kubectl config view --raw --minify \
  -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' \
  | base64 -d > ca.crt
```

For this example, replace `YOUR_API_SERVER` with the actual endpoint and
`my-cluster` with a suitable local kubeconfig cluster name:

``` bash
kubectl config set-cluster my-cluster \
  --server=https://YOUR_API_SERVER:6443 \
  --certificate-authority=ca.crt \
  --embed-certs=true
```

Add the client credentials:

``` bash
kubectl config set-credentials kashif \
  --client-certificate=kashif.crt \
  --client-key=kashif.key \
  --embed-certs=true
```

Create a context:

``` bash
kubectl config set-context kashif-context \
  --cluster=my-cluster \
  --user=kashif \
  --namespace=dev
```

Switch to it:

``` bash
kubectl config use-context kashif-context
```

Check the active context:

``` bash
kubectl config current-context
```

## Step 9 --- Test the user permissions

``` bash
kubectl get pods -n dev
```

The user should be able to list Pods.

Try an operation outside the granted permissions:

``` bash
kubectl delete pods --all -n dev
```

Expected result: `Forbidden`.

You can also test as an administrator using impersonation, if your
administrator account is permitted to impersonate users:

``` bash
kubectl auth can-i list pods --as=kashif -n dev
kubectl auth can-i delete pods --as=kashif -n dev
```

## ServiceAccount vs TLS certificate

  -----------------------------------------------------------------------
  Detail                  ServiceAccount          TLS client certificate
  ----------------------- ----------------------- -----------------------
  Typical identity        Workload/Pod            Human or external
                                                  client

  Authentication          ServiceAccount token    X.509 client
  credential                                      certificate + private
                                                  key

  RoleBinding subject     `ServiceAccount`        `User`
  kind                                            

  Identity name           ServiceAccount name and Username derived from
                          namespace               certificate subject

  RBAC required?          Yes, for API            Yes, for API
                          permissions             permissions

  Does it create a        No                      No
  different RBAC system?                          
  -----------------------------------------------------------------------

**Remember:** A certificate authenticates an identity. A RoleBinding
grants that identity permissions. A certificate by itself does not grant
access to Pods.

------------------------------------------------------------------------

# 5. Workflow C --- External Secrets Operator with AWS Secrets Manager

## Scenario

A Node.js application needs MongoDB credentials. You do not want to
store the password in source code, a Dockerfile, or a Git repository.

Instead:

1.  Store the credentials in AWS Secrets Manager.
2.  Give External Secrets Operator (ESO) permission to read that secret.
3.  Configure a SecretStore.
4.  Configure an ExternalSecret.
5.  Let ESO create/update a Kubernetes Secret.
6.  Let the application consume that Kubernetes Secret.

## Architecture

``` text
AWS Secrets Manager
  Secret: production/mongodb
  {
    "username": "...",
    "password": "..."
  }
          |
          | AWS IAM authentication
          v
External Secrets Operator
          |
          | SecretStore tells ESO how to connect
          |
          | ExternalSecret tells ESO what to retrieve
          v
Kubernetes Secret
  mongodb-secret
  - MONGO_USERNAME
  - MONGO_PASSWORD
          |
          v
Application Deployment
```

## Important concepts

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  AWS Secrets Manager                 Stores the source secret

  IAM policy and role                 Grant ESO permission to read the
                                      source secret

  EKS Pod Identity or IRSA            Provides AWS identity to the ESO
                                      controller

  External Secrets Operator           Reconciles external secret
                                      definitions

  SecretStore                         Configures a provider connection in
                                      one namespace

  ExternalSecret                      Describes which remote values to
                                      synchronize

  Kubernetes Secret                   Holds the synchronized values
                                      inside the cluster

  Deployment                          Makes the Secret available to
                                      application containers
  -----------------------------------------------------------------------

## Step 1 --- Install External Secrets Operator with Helm

Add the chart repository:

``` bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
```

Install ESO:

``` bash
helm install external-secrets \
  external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace
```

Check the installation:

``` bash
kubectl get pods -n external-secrets
kubectl get deployments -n external-secrets
kubectl get crds | grep external-secrets
```

You should find CRDs such as:

``` text
externalsecrets.external-secrets.io
secretstores.external-secrets.io
clustersecretstores.external-secrets.io
```

For a real production deployment, pin and review a chart version,
configure resource requests/limits, and follow the operator's upgrade
guidance rather than blindly using an unpinned latest chart.

## Step 2 --- Create the source secret in AWS Secrets Manager

In the AWS Console:

1.  Open **AWS Secrets Manager**.
2.  Choose **Store a new secret**.
3.  Choose **Other type of secret**.
4.  Add the following key/value pairs:

``` json
{
  "username": "admin",
  "password": "REPLACE_WITH_A_STRONG_UNIQUE_PASSWORD"
}
```

5.  Name the secret:

``` text
production/mongodb
```

6.  Select the AWS region you intend to use in the Kubernetes
    configuration.
7.  Save the secret.

Do not use the example password in a real environment. Use a unique
password and keep it out of Git.

## Step 3 --- Give ESO access to AWS

ESO needs AWS credentials to call Secrets Manager. Do not put long-lived
AWS access keys into a Kubernetes manifest.

For EKS, use a workload identity mechanism such as **EKS Pod Identity**
or **IAM Roles for Service Accounts (IRSA)**.

This guide uses EKS Pod Identity.

### 3.1 Create a least-privilege IAM policy

The policy should allow only the required actions on the specific
Secrets Manager secret. Replace the account ID, region, and secret ARN
with your actual values.

Example policy document:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:ap-southeast-2:YOUR_ACCOUNT_ID:secret:production/mongodb-*"
    }
  ]
}
```

If the secret uses a customer-managed KMS key, the role may also need
narrowly scoped `kms:Decrypt` permission for that key, and the key
policy must permit the use.

### 3.2 Create an IAM role for EKS Pod Identity

Create an IAM role with a trust relationship for the EKS Pod Identity
service principal, constrained to your cluster, namespace, and
ServiceAccount as recommended in the AWS documentation.

Attach the least-privilege Secrets Manager policy to the role.

### 3.3 Confirm the controller ServiceAccount

Check the ServiceAccount created by the Helm installation:

``` bash
kubectl get serviceaccounts -n external-secrets
```

The usual chart-created ServiceAccount name is `external-secrets`, but
verify your actual installation and Helm values.

### 3.4 Ensure the Pod Identity Agent is installed

EKS Pod Identity requires the EKS Pod Identity Agent add-on. Check the
add-on in the EKS console or with AWS CLI.

### 3.5 Associate the IAM role

Replace the placeholders:

``` bash
aws eks create-pod-identity-association \
  --cluster-name YOUR_CLUSTER_NAME \
  --namespace external-secrets \
  --service-account external-secrets \
  --role-arn arn:aws:iam::YOUR_ACCOUNT_ID:role/ESO-Secret-Reader \
  --region ap-southeast-2
```

Verify the association:

``` bash
aws eks list-pod-identity-associations \
  --cluster-name YOUR_CLUSTER_NAME \
  --namespace external-secrets \
  --region ap-southeast-2
```

If you use a different ServiceAccount name, use that exact name in the
association.

**Authentication distinction:** The IAM role is associated with the ESO
controller's ServiceAccount. The application Pod does not need AWS
access just to consume the Kubernetes Secret created by ESO.

## Step 4 --- Create the application namespace

``` bash
kubectl create namespace production
```

## Step 5 --- Create a SecretStore

A SecretStore defines how ESO connects to a provider. It is
namespace-scoped.

Create `external-secrets/01-secretstore.yaml`:

``` yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: aws-secret-store
  namespace: production
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-southeast-2
```

Apply:

``` bash
kubectl apply -f external-secrets/01-secretstore.yaml
```

Check:

``` bash
kubectl get secretstore -n production
kubectl describe secretstore aws-secret-store -n production
```

The example relies on the AWS SDK's workload credential chain, using the
credentials made available to the ESO controller by EKS Pod Identity. No
static AWS access key is placed in this YAML.

Make sure the API version is supported by the ESO version installed in
your cluster. Current ESO releases use `external-secrets.io/v1`; older
releases may have different served API versions.

## Step 6 --- Create an ExternalSecret

An ExternalSecret defines:

-   Which SecretStore to use.
-   Which remote secret to read.
-   Which properties to extract.
-   What the destination Kubernetes Secret should be called.
-   How frequently ESO should refresh it.

Create `external-secrets/02-externalsecret.yaml`:

``` yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: mongodb-external-secret
  namespace: production
spec:
  refreshInterval: 1h

  secretStoreRef:
    name: aws-secret-store
    kind: SecretStore

  target:
    name: mongodb-secret
    creationPolicy: Owner

  data:
    - secretKey: MONGO_USERNAME
      remoteRef:
        key: production/mongodb
        property: username

    - secretKey: MONGO_PASSWORD
      remoteRef:
        key: production/mongodb
        property: password
```

Apply:

``` bash
kubectl apply -f external-secrets/02-externalsecret.yaml
```

What each part means:

  -----------------------------------------------------------------------
  Field                               Meaning
  ----------------------------------- -----------------------------------
  `refreshInterval`                   How often ESO checks for updates

  `secretStoreRef`                    Which provider configuration to use

  `target.name`                       Name of the Kubernetes Secret ESO
                                      creates/manages

  `creationPolicy: Owner`             ESO owns the generated Secret
                                      through an owner reference

  `secretKey`                         Key name inside the Kubernetes
                                      Secret

  `remoteRef.key`                     Secret identifier in AWS Secrets
                                      Manager

  `remoteRef.property`                Property inside the JSON secret to
                                      extract
  -----------------------------------------------------------------------

## Step 7 --- Verify synchronization

Check the ExternalSecret:

``` bash
kubectl get externalsecret -n production
kubectl describe externalsecret mongodb-external-secret -n production
```

Look for a Ready condition with status `True`. The exact reason/message
can vary by ESO version.

Check whether the target Kubernetes Secret exists:

``` bash
kubectl get secret mongodb-secret -n production
```

List its keys without printing secret values:

``` bash
kubectl describe secret mongodb-secret -n production
```

You should see the keys:

``` text
MONGO_USERNAME
MONGO_PASSWORD
```

Avoid commands that decode and print the actual values into terminal
logs or screenshots.

## Step 8 --- Consume the Secret from a Deployment

Create `external-secrets/03-deployment.yaml`:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb-app
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mongodb-app
  template:
    metadata:
      labels:
        app: mongodb-app
    spec:
      containers:
        - name: app
          image: nginx:1.29
          ports:
            - containerPort: 80
          envFrom:
            - secretRef:
                name: mongodb-secret
```

This uses Nginx only as a simple demonstration of Secret injection. In a
real project, replace it with your application image and configure your
application to read `MONGO_USERNAME` and `MONGO_PASSWORD`.

Apply:

``` bash
kubectl apply -f external-secrets/03-deployment.yaml
kubectl rollout status deployment/mongodb-app -n production
```

Verify that both variables are present without revealing their values:

``` bash
kubectl exec -n production deploy/mongodb-app -- sh -c \
  'test -n "$MONGO_USERNAME" && test -n "$MONGO_PASSWORD" && echo "Both secret variables are present"'
```

## Step 9 --- Understand secret rotation

Suppose you update the password in AWS Secrets Manager.

The sequence is:

``` text
AWS secret value changes
        |
ESO refresh/reconciliation runs
        |
Kubernetes Secret is updated
        |
Application must load the new value
```

Important behavior:

-   Environment variables are set when a container starts. Existing
    processes do not automatically receive changed environment
    variables.
-   Restart the Deployment after the Kubernetes Secret has been updated
    if the application consumes the values as environment variables.
-   A Secret mounted as a volume is eventually updated by Kubernetes,
    but the application must be able to reload the file.
-   The ESO refresh interval controls how frequently ESO checks for
    changes; it does not make an application reload its configuration.

After confirming that the target Secret has updated, restart the
Deployment if it uses environment variables:

``` bash
kubectl rollout restart deployment/mongodb-app -n production
kubectl rollout status deployment/mongodb-app -n production
```

## Step 10 --- Understand the complete ESO sequence

``` text
1. Install External Secrets Operator
2. Create source secret in AWS Secrets Manager
3. Create least-privilege IAM policy and role
4. Associate the IAM role with ESO's ServiceAccount
5. Create application namespace
6. Create SecretStore
7. Create ExternalSecret
8. ESO creates/updates Kubernetes Secret
9. Deployment consumes Kubernetes Secret
10. Verify synchronization and application behavior
```

------------------------------------------------------------------------

# 6. SecretStore vs ClusterSecretStore

  -----------------------------------------------------------------------
  SecretStore                         ClusterSecretStore
  ----------------------------------- -----------------------------------
  Namespaced resource                 Cluster-scoped resource

  Referenced by ExternalSecrets in    Can be referenced by
  its namespace                       ExternalSecrets in multiple
                                      namespaces

  Useful for namespace/team isolation Useful for centrally managed
                                      provider configuration

  Has a smaller scope                 Requires careful access and
                                      namespace controls
  -----------------------------------------------------------------------

Namespaced example:

``` yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: aws-store
  namespace: production
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-southeast-2
```

Cluster-scoped example:

``` yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: aws-global-store
spec:
  provider:
    aws:
      service: SecretsManager
      region: ap-southeast-2
```

An ExternalSecret references a ClusterSecretStore like this:

``` yaml
secretStoreRef:
  name: aws-global-store
  kind: ClusterSecretStore
```

A ClusterSecretStore can be shared, but that does not mean every
namespace should automatically be allowed to read every external secret.
Apply provider-side IAM restrictions and ESO namespace/authorization
controls.

------------------------------------------------------------------------

# 7. Related workflow --- HTTPS for an application

Do not confuse client-certificate authentication for Kubernetes API
access with TLS termination for an application Ingress.

These solve different problems:

-   **Client certificate for Kubernetes API:** authenticates a
    user/client to the Kubernetes API server.
-   **Ingress TLS certificate:** allows clients to establish HTTPS to an
    application endpoint.

A common Ingress TLS workflow is:

``` text
Certificate issuer (for example, cert-manager + ACME CA)
                  |
                  v
          TLS certificate
                  |
                  v
       Kubernetes TLS Secret
                  |
                  v
             Ingress
                  |
                  v
          HTTPS application
```

An illustrative Ingress references a TLS Secret:

``` yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app-service
                port:
                  number: 80
```

This assumes an Ingress controller is installed and a valid
`kubernetes.io/tls` Secret named `app-tls` exists in the same namespace.
The certificate must be valid for the hostname. In production,
cert-manager can automate certificate issuance and renewal.

------------------------------------------------------------------------

# 8. Common troubleshooting

## 8.1 ServiceAccount / RBAC problems

### `kubectl auth can-i` returns `no`

Check the ServiceAccount:

``` bash
kubectl get sa app-sa -n dev
```

Check the Role:

``` bash
kubectl describe role pod-reader -n dev
```

Check the binding:

``` bash
kubectl describe rolebinding app-pod-reader -n dev
```

Common causes:

-   The RoleBinding subject name is wrong.
-   The ServiceAccount namespace is wrong.
-   The RoleBinding references the wrong Role.
-   The Role does not include the requested verb or resource.
-   The command is checking the wrong namespace.
-   The impersonating user lacks permission to impersonate the identity.

### Pod uses the wrong ServiceAccount

``` bash
kubectl get pod test-pod -n dev \
  -o jsonpath='{.spec.serviceAccountName}{"\n"}'
```

Expected:

``` text
app-sa
```

## 8.2 Certificate / CSR problems

### CSR remains Pending

``` bash
kubectl get csr
kubectl describe csr kashif-csr
```

Check whether it has been approved and whether the signer is available.

### Certificate output is empty

``` bash
kubectl get csr kashif-csr -o yaml
```

Inspect `.status.conditions` and `.status.certificate`. A certificate is
not issued merely because the CSR resource exists or has been approved;
the signer must successfully sign it.

### API server rejects the certificate

Check:

-   The certificate is signed by a CA trusted by the API server.
-   The certificate has client authentication usage.
-   The certificate is within its validity period.
-   The private key matches the certificate.
-   The certificate subject has the expected Common Name.
-   The kubeconfig points to the correct API endpoint and trusted CA.

Compare the public keys:

``` bash
openssl x509 -in kashif.crt -pubkey -noout \
  | openssl pkey -pubin -outform DER \
  | sha256sum

openssl pkey -in kashif.key -pubout -outform DER \
  | sha256sum
```

The hashes should match.

## 8.3 External Secrets problems

### ExternalSecret is not Ready

``` bash
kubectl get externalsecret -n production
kubectl describe externalsecret mongodb-external-secret -n production
```

Check ESO logs:

``` bash
kubectl logs -n external-secrets \
  deployment/external-secrets --tail=100
```

### SecretStore cannot connect to AWS

Check:

-   AWS region is correct.
-   Secret name/ARN is correct.
-   ESO's controller ServiceAccount has the intended identity
    association.
-   EKS Pod Identity Agent is installed and healthy.
-   IAM trust policy allows the intended EKS workload identity.
-   IAM policy permits `secretsmanager:GetSecretValue` and
    `secretsmanager:DescribeSecret`.
-   KMS decrypt permission and key policy are correct if a
    customer-managed key is used.
-   Network/DNS access to AWS APIs is available.

### Target Kubernetes Secret does not exist

Check:

``` bash
kubectl describe externalsecret mongodb-external-secret -n production
kubectl get events -n production --sort-by=.lastTimestamp
kubectl logs -n external-secrets deployment/external-secrets --tail=100
```

Common causes:

-   SecretStore reference is wrong.
-   External secret key is wrong.
-   JSON property name is wrong.
-   IAM access is denied.
-   The ExternalSecret API version is unsupported by the installed ESO
    release.
-   The controller cannot reach AWS.

### Application does not see the secret

Check that the Secret exists in the **same namespace** as the Pod:

``` bash
kubectl get secret mongodb-secret -n production
```

Check the Deployment's reference:

``` bash
kubectl describe deployment mongodb-app -n production
```

Check the Pod events:

``` bash
kubectl describe pod -n production -l app=mongodb-app
```

If you changed a Secret used as an environment variable, restart the
Deployment after the Secret is synchronized.

------------------------------------------------------------------------

# 9. Security and production notes

1.  **Least privilege:** Grant only the verbs, resources, namespaces,
    and external secret ARNs that a workload needs.
2.  **Dedicated ServiceAccounts:** Avoid using the `default`
    ServiceAccount for every application.
3.  **Token automounting:** Disable automatic ServiceAccount token
    mounting for Pods that do not need Kubernetes API access.
4.  **Protect private keys:** Never commit `.key` files or share them in
    chat, tickets, or repositories.
5.  **Review CSRs:** Approve only verified certificate requests. A
    client certificate authenticates the holder; RBAC still determines
    access.
6.  **Avoid static AWS credentials:** Prefer EKS Pod Identity or IRSA
    over long-lived access keys stored in Kubernetes.
7.  **Restrict secret access:** Scope IAM policies to required secret
    ARNs and KMS keys.
8.  **Protect Kubernetes Secrets:** Kubernetes Secret data is
    base64-encoded, not encrypted by base64. Enable encryption at rest
    for etcd and restrict Secret access with RBAC.
9.  **Avoid printing values:** Do not decode Secrets in CI logs, shell
    history, terminal recordings, or screenshots.
10. **Plan rotation:** Define how external values are rotated and how
    applications reload them.
11. **Review operator permissions:** ESO is a controller with
    permissions of its own. Install it with a reviewed configuration and
    keep it updated.
12. **Use network controls:** Restrict access to the Kubernetes API and
    external services where appropriate.

------------------------------------------------------------------------

# 10. Cleanup

Run cleanup commands only after you have finished practising. Confirm
the current context before deleting resources.

## ServiceAccount exercise

``` bash
kubectl delete namespace dev
```

This deletes the `dev` namespace and the resources created in it,
including both RBAC exercises.

## Certificate exercise

If you created a separate CSR:

``` bash
kubectl delete csr kashif-csr
```

Remove local private material when no longer needed:

``` bash
rm -f kashif.key kashif.csr kashif.crt ca.crt
```

Only delete files after confirming you no longer need them. Do not
remove a CA file or credential used by another cluster context.

## External Secrets exercise

Delete the application and ESO custom resources:

``` bash
kubectl delete deployment mongodb-app -n production
kubectl delete externalsecret mongodb-external-secret -n production
kubectl delete secretstore aws-secret-store -n production
kubectl delete namespace production
```

If ESO was installed only for this lab, uninstall it:

``` bash
helm uninstall external-secrets -n external-secrets
kubectl delete namespace external-secrets
```

Remove the AWS Pod Identity association and IAM role/policy created for
this lab using the AWS Console or the corresponding AWS CLI commands.
Delete the AWS Secrets Manager secret only if you are certain it is not
used elsewhere. If you intend to delete it, consider the recovery window
and your organization's retention policy.

------------------------------------------------------------------------

# 11. Workflow revision sheet

Memorize the sequence, not every line of YAML.

## A. RBAC with ServiceAccount

``` text
Namespace
  -> ServiceAccount
  -> Role
  -> RoleBinding
  -> Pod/Deployment uses serviceAccountName
  -> Verify
```

**Use case:** An application running inside Kubernetes needs access to
the Kubernetes API.

## B. RBAC with TLS client certificate

``` text
Private key
  -> CSR
  -> Submit CSR
  -> Approve CSR
  -> Signed certificate
  -> Role
  -> RoleBinding with kind: User
  -> kubeconfig
  -> Verify
```

**Use case:** A human or external client authenticates to the Kubernetes
API using a client certificate.

## C. External Secrets with AWS

``` text
Install ESO
  -> Store secret in AWS Secrets Manager
  -> IAM policy + role
  -> EKS workload identity association
  -> SecretStore
  -> ExternalSecret
  -> Kubernetes Secret
  -> Deployment consumes Secret
  -> Verify and plan rotation
```

**Use case:** An application needs credentials stored in an external
secret manager.

## D. Application HTTPS

``` text
Certificate issuer
  -> TLS certificate
  -> Kubernetes TLS Secret
  -> Ingress references Secret
  -> HTTPS
```

**Use case:** Users need secure HTTPS access to an application.

## E. Persistent storage

``` text
StorageClass
  -> PersistentVolumeClaim
  -> PersistentVolume (often dynamically provisioned)
  -> Pod mounts the claim
  -> Application uses persistent data
```

**Use case:** Application data must survive Pod replacement.

------------------------------------------------------------------------

# 12. Practice exercises

Try these without looking at the solution first.

### Exercise 1 --- ServiceAccount RBAC

Create a ServiceAccount called `monitoring-sa` in namespace
`monitoring`.

Give it permission to:

-   Get Pods.
-   List Pods.
-   Watch Pods.
-   Read Services.

Do not allow it to delete Pods.

Verify each permission using `kubectl auth can-i`.

### Exercise 2 --- Certificate RBAC

Create a client certificate for a user named `developer`.

Give that user read-only access to Deployments in namespace `dev`.

Verify that the user can list Deployments but cannot delete them.

### Exercise 3 --- External Secrets

Create an AWS Secrets Manager secret called `staging/api`.

Store:

``` json
{
  "api_key": "REPLACE_WITH_A_TEST_VALUE",
  "api_url": "https://api.example.com"
}
```

Create an ExternalSecret that produces a Kubernetes Secret called
`api-config` with keys:

-   `API_KEY`
-   `API_URL`

Mount or expose those values to a test application. Do not print the
secret values.

### Exercise 4 --- Troubleshooting

Intentionally introduce one error at a time:

-   Wrong RoleBinding ServiceAccount name.
-   Wrong certificate Common Name in the RoleBinding.
-   Wrong AWS secret name in `remoteRef.key`.
-   Wrong JSON property in `remoteRef.property`.
-   Wrong namespace for a Secret reference.

Use `kubectl describe`, `kubectl get events`, `kubectl auth can-i`, and
ESO logs to identify the issue.

------------------------------------------------------------------------

# 13. Official documentation

Use official documentation to confirm details for the Kubernetes and ESO
versions installed in your environment.

-   [Kubernetes RBAC
    authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
-   [Kubernetes
    ServiceAccounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
-   [Kubernetes
    authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
-   [Kubernetes
    CertificateSigningRequest](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
-   [Kubernetes
    Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
-   [External Secrets Operator
    documentation](https://external-secrets.io/)
-   [ESO AWS Secrets Manager
    provider](https://external-secrets.io/latest/provider/aws-secrets-manager/)
-   [Amazon EKS Pod
    Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
-   [Amazon EKS IAM roles for service accounts
    (IRSA)](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)

------------------------------------------------------------------------

## Final reminder

When you forget a Kubernetes workflow, ask yourself:

1.  **What identity is making the request?**
2.  **How is that identity authenticated?**
3.  **Which resource grants it permission?**
4.  **How is that permission connected to the identity?**
5.  **How can I verify the result?**

For external secrets, ask:

1.  **Where is the original secret stored?**
2.  **How does ESO authenticate to that provider?**
3.  **Which SecretStore defines the connection?**
4.  **Which ExternalSecret defines the data mapping?**
5.  **Which Kubernetes Secret does the application consume?**

If you can answer these questions, you understand the workflow rather
than merely memorizing YAML.
