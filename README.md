##  Calico deployment runbook - Enable Calico in EKS managed Kubernetes service. 

EKS has built-in support for Calico, providing a robust implementation of the full Kubernetes Network Policy API. EKS users wanting to go beyond Kubernetes network policy capabilities can make full use of the Calico Network Policy API.

Calico can also be used for networking on EKS in place of the default AWS VPC networking without the need to use IP addresses from the underlying VPC. This allows you to take advantage of the full set of Calico networking features, including Calico's flexible IP address management capabilities.

## Calico Deployment Runbook (Tigera Operator, Manifest Install)

This runbook covers installing Calico via the Tigera operator manifest, verifying a healthy deployment, and testing that network policy enforcement actually works.

Tested against: EKS cluster running the AWS VPC CNI alongside Calico, Calico apiserver `v3.32.1`.

---

## Prerequisites

- `kubectl` access with cluster-admin permissions
- A cluster with the AWS VPC CNI (or your CNI of choice) already installed for pod networking
- No conflicting network policy enforcement already active (see **Known Issue** below if using EKS)

## 1. Configure AWS VPC CNI to annotate Pods with their IPs. 

Note: The requirement to grant the "patch" permission to the aws-node daemonset to avoid permission errors. This setting ensures that pod IPs propagate quickly from AWS VPC CNI to Calico.

```bash
cat << EOF > append.yaml
- apiGroups:
  - ""
  resources:
  - pods
  verbs:
  - patch
EOF

kubectl apply -f <(cat <(kubectl get clusterrole aws-node -o yaml) append.yaml)
kubectl set env  -n kube-system daemonset/aws-node ANNOTATE_POD_IP=true
```

## 2. Install the Tigera Operator and custom resource definitions.

```bash
# i. Install the Tigera operator and CRDs
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.1/manifests/v1_crd_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.1/manifests/tigera-operator.yaml

# ii. Configure the Calico installation. (Apply the Installation and APIServer custom resources)
#    (adjust the CIDR to match your cluster's pod network range)
kubectl create -f - <<EOF
apiVersion: operator.tigera.io/v1
kind: Installation
metadata:
  name: default
spec:
  kubernetesProvider: EKS
  cni:
    type: AmazonVPC
  calicoNetwork:
    bgp: Disabled
---

# This section configures the Calico API server.
# For more information, see: https://docs.tigera.io/calico/latest/reference/installation/api#operator.tigera.io/v1.APIServer
apiVersion: operator.tigera.io/v1
kind: APIServer
metadata:
  name: default
spec: {}

---

# Configures the Calico Goldmane flow aggregator.
apiVersion: operator.tigera.io/v1
kind: Goldmane
metadata:
  name: default

---

# Configures the Calico Whisker observability UI.
apiVersion: operator.tigera.io/v1
kind: Whisker
metadata:
  name: default
EOF
```

The operator (in the `tigera-operator` namespace) reconciles these CRs and deploys everything into `calico-system`: `calico-node`, `calico-kube-controllers`, `calico-typha`, `calico-apiserver`, `csi-node-driver`, `goldmane`, and `whisker`.

---

## 3. Post-Install Validation

### 3.1 Check overall component health

```bash
kubectl get tigerastatus
```

Every row should read `AVAILABLE=True`, `PROGRESSING=False`, `DEGRADED=False`:

```
NAME        AVAILABLE   PROGRESSING   DEGRADED   MESSAGE
apiserver   True        False         False      All objects available
calico      True        False         False      All objects available
goldmane    True        False         False      All objects available
ippools     True        False         False      All objects available
tiers       True        False         False      All objects available
whisker     True        False         False      All objects available
```

If `apiserver` (or anything downstream of it — `goldmane`, `whisker`, `tiers`) shows `AVAILABLE=False` with a message like:

```
failed to get API group resources: unable to retrieve the complete list of server APIs:
projectcalico.org/v3: the server is currently unable to handle the request
```

...it means the `calico-apiserver` deployment itself isn't ready yet. Diagnose with:

```bash
# Pod status and restarts
kubectl get pods -n calico-system -l k8s-app=calico-apiserver -o wide

# Scheduling / sandbox / readiness-probe issues
kubectl describe pod -n calico-system -l k8s-app=calico-apiserver

# Application-level errors (cert issues, datastore connectivity, handler timeouts)
kubectl logs -n calico-system -l k8s-app=calico-apiserver --tail=100

# The operator's own view of the rollout
kubectl get apiserver default -o yaml
kubectl logs -n tigera-operator deploy/tigera-operator --tail=200
```

Common root causes seen in practice:
- **Node scheduling delays** (autoscaler taints, node capacity) — pod stuck `Pending`, resolves once a suitable node is available.
- **CNI sandbox failures** (`FailedCreatePodSandBox`) — often transient on EKS if the VPC CNI's network policy agent is also active; resolves once the node's networking settles.
- **Backend watcher timeouts** in the apiserver logs (`Timeout or abort while handling`, cycling `Main client watcher loop` start/terminate) — indicates flaky connectivity between the apiserver pod and `kube-apiserver`, usually transient during the first minute or two after pod start.

### 3.2 Check the dataplane and pod inventory

```bash
# All Calico pods should be Running with 0 restarts
kubectl get pods -n calico-system

# Confirm the datastore is queryable through the apiserver
kubectl get ippools.crd.projectcalico.org -o wide
kubectl get felixconfigurations.crd.projectcalico.org

# Confirm pod IPs are being assigned from the expected Calico pool
kubectl get pods -A -o wide
```

---

## 4. Test Policy Enforcement

This test proves Calico is not just running but actually enforcing policy end-to-end (datastore → apiserver → Felix dataplane).

### 4.1 Set up test pods

```bash
kubectl create namespace policy-test
kubectl run web --image=nginx --labels="app=web" -n policy-test
kubectl run client --image=busybox --labels="app=client" -n policy-test -- sleep 3600

WEB_IP=$(kubectl get pod web -n policy-test -o jsonpath='{.status.podIP}')
```

### 4.2 Confirm baseline connectivity (no policy applied yet)

```bash
kubectl exec -n policy-test client -- wget -qO- --timeout=3 $WEB_IP
```

Expect this to succeed — proves pod-to-pod networking works before enforcement is added.

### 4.3 Apply a default-deny-with-allow policy

```yaml
# allow-client-only.yaml
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: allow-client-only
  namespace: policy-test
spec:
  selector: app == 'web'
  types:
    - Ingress
  ingress:
    - action: Allow
      protocol: TCP
      source:
        selector: app == 'client'
      destination:
        ports:
          - 80
```

```bash
kubectl apply -f allow-client-only.yaml
```

### 4.4 Verify allowed traffic still works

```bash
kubectl exec -n policy-test client -- wget -qO- --timeout=3 $WEB_IP
```

Expect success — `client` matches the explicit allow rule.

### 4.5 Verify unlabeled traffic is blocked

```bash
kubectl run intruder --image=busybox --labels="app=intruder" -n policy-test -- sleep 3600
kubectl exec -n policy-test intruder -- wget -qO- --timeout=3 $WEB_IP
```

Expect a **timeout** (`wget: download timed out`), not a connection refusal — Calico drops denied packets rather than rejecting them, so a timeout is the correct signature of a working deny rule.

If step 4.4 succeeds and step 4.5 times out, Calico is confirmed healthy and enforcing policy correctly.

### 4.6 Cleanup

```bash
kubectl delete namespace policy-test
```

---

## 5. Quick Reference: Health Check Commands

| Purpose | Command |
|---|---|
| Overall component status | `kubectl get tigerastatus` |
| Calico pod health | `kubectl get pods -n calico-system` |
| Felix/BIRD agent readiness | `kubectl exec -n calico-system <calico-node-pod> -- calico-node -felix-ready` |
| Operator rollout state | `kubectl get apiserver default -o yaml` |
| Operator logs | `kubectl logs -n tigera-operator deploy/tigera-operator` |
| Apiserver logs | `kubectl logs -n calico-system -l k8s-app=calico-apiserver` |
| IP pool config | `kubectl get ippools.crd.projectcalico.org -o wide` |
