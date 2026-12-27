# Kubernetes Monitoring Stack (Prometheus & Grafana)

A documented, repeatable setup for deploying **`kube-prometheus-stack`** via Helm on a local multi-VM Kubernetes cluster (Vagrant / VirtualBox).

This repository captures the installation workflow, permanent Helm overrides for local VM environments, access instructions, and solutions for common lab issues (NodePort exposure, VM clock drift, control-plane false alarms, and Grafana data source proxy errors).

---

## Stack Overview

Deploying the `prometheus-community/kube-prometheus-stack` Helm chart installs:
* **Prometheus** — Metrics collection, storage, and alerting rules
* **Grafana** — Pre-built Kubernetes cluster dashboards and visualization
* **Alertmanager** — Alert routing and management
* **Node Exporter** — Host-level CPU, memory, disk, and network metrics
* **kube-state-metrics** — Kubernetes object state metrics

---

## Prerequisites

* A running Kubernetes cluster (multi-VM Vagrant / VirtualBox or similar lab environment)
* `kubectl` configured to communicate with the cluster
* `helm` v3 installed
* Network access from your host machine to the VM node IPs

---

## Installation

### 1. Add the Helm Repository & Create Namespace

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
```

### 2. Install `kube-prometheus-stack`

```bash
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring
```

Verify that all pods are running:

```bash
kubectl get pods -n monitoring
```

---

## Permanent Helm Configuration (Lab / Multi-VM)

Manual `kubectl patch` changes are overwritten during subsequent Helm upgrades. Use the following `helm upgrade` command to permanently expose services via `NodePort` and suppress false-alarm control-plane alerts common in local VM clusters:

```bash
helm upgrade prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --reuse-values \
  --set prometheus.service.type=NodePort \
  --set grafana.service.type=NodePort \
  --set kubeControllerManager.enabled=false \
  --set kubeScheduler.enabled=false \
  --set kubeProxy.enabled=false \
  --set kubeEtcd.enabled=false \
  --set defaultRules.rules.etcd=false \
  --set defaultRules.rules.kubeControllerManager=false \
  --set defaultRules.rules.kubeScheduler=false
```

### Why these flags are used
* **`service.type=NodePort`**: Exposes Prometheus and Grafana directly on the VM IP addresses without requiring active `kubectl port-forward` sessions.
* **`kube*.enabled=false`**: Disables scraping for control-plane components that bind strictly to `127.0.0.1` on master nodes in local lab clusters.
* **`defaultRules.rules.*=false`**: Removes orphaned alerting rules (such as `KubeControllerManagerDown`, `etcdMembersDown`, and etcd quorum warnings) once those scrapers are disabled.

---

## Accessing the Dashboards

Find the assigned `NodePort` values:

```bash
kubectl get svc -n monitoring | grep -E 'prometheus-prometheus|grafana'
```

Find your VM IP address:

```bash
ip route get 1.1.1.1 | awk '{print $7}'
```

Open the services in your browser using your VM IP and the mapped NodePorts (example ports shown from the original deployment):

| Service | URL |
| :--- | :--- |
| **Prometheus UI** | `http://<YOUR_VM_IP>:30090` |
| **Grafana UI** | `http://<YOUR_VM_IP>:30868` |

### Grafana Credentials
* **Username:** `admin`
* **Password:**
  ```bash
  kubectl get secret --namespace monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
  ```

---

## Troubleshooting

### 1. "This site can't be reached"
`kubectl port-forward` binds to `localhost` inside the VM, making it unreachable from your host laptop browser. Use the `NodePort` configuration above instead.

### 2. Time Drift Warning / "No data" in Grafana
Paused or sleeping VirtualBox/Vagrant VMs often suffer clock drift, causing Prometheus timestamps to fall outside Grafana's default query window. Force a clock sync inside the VM:

```bash
sudo systemctl restart systemd-timesyncd
date
```

If drift persists, reboot the VMs from your host machine:

```bash
vagrant halt && vagrant up
```

### 3. Grafana "Failed to fetch" Error
If Grafana's Prometheus data source fails to test from your browser:
1. Go to **Connections / Data Sources** → **Prometheus**.
2. Set **Access** to **Server (Proxy)**.
3. Confirm the **URL** is:
   ```text
   http://prometheus-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090
   ```
4. Click **Save & test**.

---

## Useful Debugging Commands

```bash
# Check Prometheus Operator logs
kubectl logs -l app.kubernetes.io/name=prometheus-operator -n monitoring --tail=100

# Check core Prometheus engine logs
kubectl logs statefulset/prometheus-prometheus-kube-prometheus-prometheus -n monitoring -c prometheus --tail=100
```

---

## License

This documentation is open for personal and educational use. Feel free to adapt the Helm flags for your own Kubernetes lab environment.
