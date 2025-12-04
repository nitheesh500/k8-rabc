RBAC = Role-Based Access Control
Means: “Who can do what?”

It has 4 building blocks:

Role

ClusterRole

RoleBinding

ClusterRoleBinding

Once you understand these 4, you understand all of Kubernetes permissions.

🟦 1. NAMESPACES — THE ROOT CONCEPT

Kubernetes has 2 types of resources:

A) Namespaced resources (live inside a namespace)

Examples:

Pods

Services

Deployments

ConfigMaps

Secrets

PVCs

These exist like:
namespace/dev → pods inside dev

B) Cluster-scoped resources (no namespace)

Examples:

Nodes

PersistentVolumes (PV)

StorageClasses

Namespaces themselves

ClusterRoles

ClusterRoleBindings

These exist at cluster level, not inside a namespace.

🟨 2. ROLE (Namespace-level permission)

A Role gives permissions ONLY inside one namespace.

Example:
A Role in dev namespace can only control things inside dev.

❌ A Role cannot:

give access to nodes

give access to other namespaces

give access to cluster-wide stuff

Role is always tied to a namespace.

🟧 3. CLUSTERROLE (Cluster-wide or reusable role)

A ClusterRole is like a Role but works at cluster level.

It can give access to:

1️⃣ Namespaced resources

(Example: pods, configmaps)

2️⃣ Cluster-scoped resources

(Example: nodes, PVs)

3️⃣ Can be reused across namespaces

(very important)

So ClusterRole = super-role that can work anywhere

🟩 4. ROLEBINDING (Bind user to a Role / ClusterRole inside a namespace)

RoleBinding says:

“Give this user these permissions inside this namespace”

RoleBinding can bind to:

Role

ClusterRole

🔹 If it binds ClusterRole → ClusterRole is restricted to that namespace
(for that user)

🟥 5. CLUSTERROLEBINDING (Bind user to ClusterRole for whole cluster)

ClusterRoleBinding says:

“Give this user these permissions across entire cluster”

It can only bind ClusterRole.
(Not Role)

This gives access everywhere.

🎯 Now the MOST CONFUSING PART — AND THE MOST IMPORTANT

The question always is:

EX: Why do we use ClusterRole for namespaced things like ConfigMaps?

Here is the answer in baby-simple terms:

🧠 Role vs ClusterRole (Core Difference)
Role

works ONLY in 1 namespace

cannot be reused

cannot access cluster-level stuff

ClusterRole

can be used cluster-wide OR inside namespaces

can access cluster-level resources

can be reused across namespaces

can also give namespaced permissions

ClusterRole is more flexible. Role is limited.

🌟 BIGGEST MISUNDERSTANDING CLEARED

You think:

“ConfigMap is namespaced. So I must use Role, not ClusterRole.”

Incorrect.

Even though ConfigMap is namespaced,
ClusterRole also knows how to give permissions on namespaced resources.

ClusterRole is simply more powerful.

✔ SIMPLE EXAMPLE TO FIX CONFUSION

You want to allow a user to read ConfigMaps in dev namespace.

You have 2 choices:

🔹 Option A: Use Role

(works fine)

Role (namespace: dev -> allow get configmaps)
RoleBinding (namespace: dev -> bind user)

🔹 Option B: Use ClusterRole

Why? Because Kubernetes already has view, edit, admin etc.

These are ClusterRoles but can be used inside namespaces!

ClusterRole: view
RoleBinding (namespace: dev) 
   → binds this ClusterRole only for dev namespace


User can only read ConfigMaps in dev
even though the ClusterRole is cluster-scoped.

🌈 SUMMARY TABLE — SUPER SIMPLE
Resource	                Scope	    Meaning

Role	                    Namespace	Permissions inside ONE namespace
ClusterRole	                Cluster	    Can give cluster-wide or namespaced permissions
RoleBinding	                Namespace	Apply permissions (Role or ClusterRole) to user
                                        in ONE namespace
ClusterRoleBinding	        Cluster 	Apply ClusterRole to user for ALL namespaces

Scenario 1 — Give user access ONLY to dev namespace

Use:

Role

RoleBinding

Role (dev namespace)
RoleBinding (dev namespace)


User has access only to dev.

📌 Scenario 2 — Give user access to ALL namespaces

Use:

ClusterRole

ClusterRoleBinding

ClusterRole
ClusterRoleBinding


User sees everything.

📌 Scenario 3 — Give access to specific namespaces (dev + test only)

Use:

ClusterRole (common rules)

Two RoleBindings (one per namespace)

ClusterRole
RoleBinding (dev)
RoleBinding (test)


User has access to only those 2 namespaces.

📌 Scenario 4 — Allow user to read nodes

Nodes are cluster-scoped → Role will NEVER work.

You must use:

ClusterRole

ClusterRoleBinding

📌 Scenario 5 — Allow user to read configmaps in dev

ConfigMaps are namespaced.
Role works.
ClusterRole also works (when used with RoleBinding).

So acceptable:

Option A:

Role + RoleBinding


Option B:

ClusterRole + RoleBinding

🟦 Part 10 — The BIG Confusion Everyone Has

“ClusterRole can access namespaced resources???”

YES.
ClusterRole = master list of permissions.

Example ClusterRole:

rules:
- apiGroups: [""]
  resources: ["pods", "configmaps"]
  verbs: ["get", "list"]


Then RoleBinding restricts it to a specific namespace.

ClusterRole becomes "namespaced" only for that user.




Pratcial Examples visual

how your EKS pod can securely read MySQL username/password from AWS Secrets Manager.

step1:
Enable OIDC provider for your EKS cluster (IRSA)
eksctl utils associate-iam-oidc-provider \
  --cluster your-cluster-name \
  --approve

step2:
You create an IAM Role and attach policy that is allowed to read a specific secret in AWS Secrets Manager.

step3:
Associate Created IAM role with a Kubernetes service account. You can use either eksctl or the AWS CLI.

eksctl create iamserviceaccount \
--cluster=expense \
--namespace=expense \
--name=expense-mysql-secret \
--attach-policy-arn=arn:aws:iam::315069654700:policy/ExpenseMySQLSecretRead \
--override-existing-serviceaccounts \
--region us-east-1 \
--approve

this command will create IAM role with policy ExpenseMySQLSecretRead and integrate with EKS SA


step4: 
apiVersion: v1
kind: ServiceAccount
metadata:
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::315069654700:role/eksctl-expense-addon-iamserviceaccount-expens-Role1-XUPebrTfkrjM
  creationTimestamp: "2025-03-17T02:22:46Z"
  labels:
    app.kubernetes.io/managed-by: eksctl
  name: expense-mysql-secret
  namespace: expense
  resourceVersion: "7864"
  uid: 8c97086a-9360-4a82-b77f-142fe47ce1c2

  step5:
  Attach the ServiceAccount to your backend Deployment