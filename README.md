# Kubernetes Operators – CRD and Controller Explained

## 1. What is a Kubernetes Operator?

A Kubernetes Operator is an application-specific controller that automates the deployment, configuration, monitoring, maintenance, and recovery of applications running inside Kubernetes.

Think of an Operator as a Kubernetes administrator who understands how to manage a particular application.

**Example:** A MySQL Operator acts like a database administrator who manages MySQL databases inside Kubernetes.

It can automate:
- MySQL installation and configuration.
- Database replication.
- High availability.
- Primary and secondary database management.
- Automatic failover.
- Database recovery.

## 2. Native Kubernetes Objects

Kubernetes already provides built-in objects such as:

- Pod
- Deployment
- Service
- ConfigMap
- Secret
- PersistentVolume
- StatefulSet

These are called native Kubernetes resources.

However, Kubernetes does not natively understand how to manage all the application-specific operations of a MySQL database cluster, such as database replication, primary election, and database-aware failover.

This is where Kubernetes Operators come into the picture.

## 3. What is CRD?

CRD stands for **Custom Resource Definition**.

Kubernetes already understands what a Pod, Deployment, and Service are.

But initially, Kubernetes does not understand a custom resource type called `MySQLCluster`.

We can extend Kubernetes by introducing a new resource type using a CRD.

### Example: MySQLCluster YAML

```yaml
apiVersion: mysql.example.com/v1
kind: MySQLCluster
metadata:
  name: my-database
spec:
  replicas: 3
  version: "8.0"
  highAvailability: true
```

Explanation:

- `MySQLCluster` – Custom resource type.
- `replicas: 3` – Requests three database instances.
- `version: 8.0` – Requests a particular MySQL version.
- `highAvailability: true` – Requests an HA configuration.

**Important:**

- CRD (Custom Resource Definition) defines a new resource type.
- CR (Custom Resource) is an actual instance of that resource type.

The above YAML is an example of a Custom Resource. It assumes that a compatible MySQL Operator has already installed the corresponding CRD.

## 4. What is a Kubernetes Operator?

An Operator generally consists of two important components:

### 1. CRD – Custom Resource Definition

- Extends Kubernetes with a new resource type.
- Defines what configuration users can provide.
- Example: `MySQLCluster`.

### 2. Controller – The Brain of the Operator

- Continuously watches the custom resources.
- Reads the desired configuration.
- Compares desired state with actual state.
- Takes corrective action to achieve the desired state.

An actual Operator may also include RBAC permissions, configuration, webhooks, and other components.

## 5. How Does a MySQL Operator Work?

Suppose we create the following MySQL cluster:

```yaml
apiVersion: mysql.example.com/v1
kind: MySQLCluster
metadata:
  name: my-database
spec:
  replicas: 3
  highAvailability: true
```

The Operator controller watches this resource.

It understands that we want:

- Three MySQL instances.
- High availability.
- Database replication.
- Automatic recovery if a database instance fails.

The controller creates and manages the necessary Kubernetes resources.

For example:

- StatefulSet
- Pods
- Services
- PersistentVolumeClaims
- Secrets
- ConfigMaps

The Operator uses native Kubernetes resources to build and manage the MySQL database environment.

## 6. Complete Operator Workflow

```text
             Install MySQL Operator
                       |
                       v
              CRD + Controller
                       |
                       v
             Create MySQLCluster
                  YAML File
                       |
                       v
             Kubernetes API Server
                       |
                       v
             Operator Controller
               Watches Custom Resource
                       |
                       v
                Reconciliation
             Desired State vs Actual State
                       |
                       v
             Create/Manage Resources
                       |
             ----------------------
             |         |          |
             v         v          v
          StatefulSet Service    PVC
             |
             v
          MySQL Pods
             |
             v
        MySQL Cluster
             |
             v
        High Availability
```

## 7. How Does High Availability Work?

Imagine we have three MySQL instances:

| Instance | Role | Status |
|---|---|---|
| MySQL-1 | Primary | Running |
| MySQL-2 | Secondary | Running |
| MySQL-3 | Secondary | Running |

Now imagine MySQL-1 crashes.

What happens?

1. The Operator detects that the primary database has failed.
2. It uses database-specific logic to determine the appropriate recovery action.
3. Depending on the HA implementation, it may promote a healthy secondary to primary.
4. It restores or replaces the failed instance.
5. It ensures the cluster returns to the desired configuration.

**Important:** Exact failover and recovery behavior depends on the particular MySQL Operator and its configuration.

This is the real power of an Operator.

A normal Kubernetes Deployment knows how to manage Pods.

A MySQL Operator understands database-specific operations such as replication, primary election, failover, and recovery.

## 8. Difference Between Deployment and Operator

| Kubernetes Deployment | MySQL Operator |
|---|---|
| Manages application Pods | Manages MySQL database lifecycle |
| Maintains desired Pod replicas | Maintains desired database cluster |
| Restarts failed containers through Kubernetes | Can perform database-aware recovery |
| Does not understand MySQL replication | Understands MySQL replication |
| General-purpose controller | Application-specific controller |

**In simple terms:**

- Deployment knows how to manage Pods.
- MySQL Operator knows how to manage MySQL.

## 9. What is a Reconciliation Loop?

One of the most important concepts in Kubernetes Operators is the Reconciliation Loop.

Suppose your YAML says:

```yaml
spec:
  replicas: 3
```

But currently only two MySQL instances are healthy.

The Operator compares:

| Desired State | Actual State |
|---|---|
| 3 MySQL instances | 2 MySQL instances |

The controller detects the difference and takes corrective action.

It attempts to bring the actual state back to the desired state.

Eventually:

| Desired State | Actual State |
|---|---|
| 3 MySQL instances | 3 MySQL instances |

This process runs continuously.

**Reconciliation = Continuously comparing desired state with actual state and taking corrective action.**

## 10. Important Kubernetes Operator Terminology

| Term | Simple Meaning |
|---|---|
| CRD | Teaches Kubernetes a new resource type |
| CR | An actual instance of that custom resource |
| Controller | Watches resources and takes corrective action |
| Operator | Application-specific automation using controllers and custom resources |
| Reconciliation Loop | Keeps actual state aligned with desired state |

## 11. Real-World Kubernetes Operators

### MySQL Operator
Automates MySQL database management, replication, and high availability.

### Prometheus Operator
Automates Prometheus monitoring configuration and management inside Kubernetes.

Other examples include:

- PostgreSQL Operators
- MongoDB Operators
- Redis Operators
- Elasticsearch Operators

## 12. Final Takeaway

Without an Operator:

You tell Kubernetes how to run your application using native resources.

With an Operator:

You tell Kubernetes what you want, and the Operator knows how to manage that application's lifecycle to achieve it.

**Remember this simple formula:**

```text
CRD       = Defines what Kubernetes should understand.

CR        = Defines what the user wants.

Controller = Watches and takes corrective action.

Operator  = Application-specific automation.
```

## 13. Official Documentation

- [Kubernetes Operators](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Custom Resource Definitions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)

---

**Learning Note:** Kubernetes Operators are particularly useful when managing stateful applications such as MySQL, PostgreSQL, MongoDB, and Elasticsearch because these applications require more than simply restarting failed Pods. They require application-aware operational logic.
