# Kubernetes Monitoring Setup: Prometheus & Grafana (Helm)

This document summarizes the complete installation, configuration, and troubleshooting process for deploying `kube-prometheus-stack` on a multi-VM (Vagrant/VirtualBox) Kubernetes cluster.

---

## 1. Initial Installation via Helm

We used the official `kube-prometheus-stack` Helm chart, which installs Prometheus, Grafana, Alertmanager, and Node Exporters pre-configured for Kubernetes.

```bash
# 1. Add the Prometheus Community repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

# 2. Update local Helm chart registry
helm repo update

# 3. Create a dedicated monitoring namespace
kubectl create namespace monitoring

# 4. Install the stack
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring
```

### Verification Commands
```bash
# Check pod health
kubectl get pods -n monitoring

# Check services
kubectl get svc -n monitoring
```

---

## 2. Final Permanent Helm Configuration

During troubleshooting, we learned that manual `kubectl patch` commands get overwritten during subsequent `helm upgrade` runs. To make our configuration permanent, we applied these values directly via Helm:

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

### What this configuration does:
*   **`service.type=NodePort`**: Permanently exposes Prometheus and Grafana on the VM node IPs so they can be accessed from a host laptop browser.
*   **Disables Control Plane Scrapers (`kubeControllerManager`, `kubeScheduler`, `kubeProxy`, `kubeEtcd`)**: Prevents false-alarm alerts in local VM clusters where control plane components bind strictly to `127.0.0.1` on the master node.
*   **Disables Default Rules (`defaultRules.rules.*`)**: Purges phantom alerting rules (like `etcdMembersDown` or quorum loss) caused by disabling the scrapers above.

---

## 3. Access Details & Credentials

### Assigned NodePorts
Based on `kubectl get svc -n monitoring`:
*   **Prometheus Web UI:** `http://<YOUR_VM_IP>:30090` (Mapped `9090:30090/TCP`)
*   **Grafana Dashboard:** `http://<YOUR_VM_IP>:30868` (Mapped `80:30868/TCP`)

*(To find your VM IP if needed: `ip route get 1.1.1.1 | awk '{print $7}'`)*

### Grafana Login
*   **Username:** `admin`
*   **Retrieve Password:**
    ```bash
    kubectl get secret --namespace monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
    ```

---

## 4. Troubleshooting Fixes Applied

### A. "This site can't be reached" (Host vs. VM Networking)
*   **Cause:** `kubectl port-forward` binds to `localhost` inside the VM, making it unreachable from the physical laptop's browser.
*   **Fix:** Exposed both services permanently using `NodePort` via Helm.

### B. Time Drift Warning (`1h 52m` difference) & "No data" in Grafana
*   **Cause:** VirtualBox/Vagrant VM clocks drift when paused or sleeping, causing Prometheus timestamps to mismatch the browser's time window.
*   **Fix:** Force time synchronization inside the VM:
    ```bash
    sudo systemctl restart systemd-timesyncd
    date
    ```
    *(If the drift persists on VirtualBox, run `vagrant halt && vagrant up` from your host machine.)*

### C. Grafana "Failed to fetch" Error
*   **Cause:** The Prometheus data source in Grafana was attempting to connect via **Browser** mode instead of **Server (Proxy)** mode.
*   **Fix:** In Grafana UI → **Connections / Data Sources** → **Prometheus**:
    1. Set **Access** to **Server (Proxy)**.
    2. Ensure the **URL** is set to:
       ```text
       http://prometheus-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090
       ```
    3. Click **Save & test**.

---

## 5. Quick Reference: Useful Commands

```bash
# View Prometheus & Grafana NodePorts
kubectl get svc -n monitoring | grep -E 'prometheus-prometheus|grafana'

# Check Operator logs if configuration isn't updating
kubectl logs -l app.kubernetes.io/name=prometheus-operator -n monitoring --tail=100

# Check core Prometheus engine logs
kubectl logs statefulset/prometheus-prometheus-kube-prometheus-prometheus -n monitoring -c prometheus --tail=100
```