# Kubernetes Cluster Deployment with Ansible

![Kubernetes Logo](https://kubernetes.io/images/kubernetes-horizontal-color.png)

## Overview
This repository provides a complete, automated solution for deploying a production-grade Kubernetes cluster using Ansible. The setup includes:

- 1 Master node (Control Plane)
- 2 Worker nodes (Compute)
- Containerd container runtime
- Flannel CNI networking
- Secure, repeatable infrastructure-as-code deployment

## Architecture
M[Master Node] -->|Manages| W1[Worker 1]
M -->|Manages| W2[Worker 2]
M -->|Network| F[Flannel CNI]
W1 -->|Network| F
W2 -->|Network| F


## Prerequisites
- **Infrastructure**: 
  - 3 Ubuntu 22.04 LTS instances (1 master, 2 workers)
  - Minimum specs: 2 vCPU, 4GB RAM, 20GB disk
- **Access**:
  - SSH access to all nodes
  - Private key for authentication
- **Tools**:
  - Ansible 2.14+ on control machine
  - Python 3.8+

## Network Configuration
### Security Group Requirements
| Port Range       | Protocol | Purpose                                    |
|------------------|----------|--------------------------------------------|
| 22               | TCP      | SSH Administration                         |
| 6443             | TCP      | Kubernetes API Server                      |
| 2379-2380        | TCP      | etcd Server Client API                     |
| 10250            | TCP      | Kubelet API                                |
| 10256            | TCP      | kube-proxy                                 |
| 10257            | TCP      | kube-controller-manager                    |
| 10259            | TCP      | kube-scheduler                             |
| 8472             | UDP      | Flannel VXLAN Networking                   |
| 30000-32767      | TCP/UDP  | NodePort Services                          |
| 8285             | UDP      | Flannel UDP Backend (Additional)           |
| 80               | TCP      | HTTP Services (Optional)                   |
| 443              | TCP      | HTTPS Services (Optional)                  |
|------------------|----------|--------------------------------------------|
## Repository Structure


### Key Components
1. **Common Role** (applies to all nodes):
   - Disables swap
   - Installs dependencies
   - Configures kernel parameters
   - Installs containerd runtime
   - Sets up Kubernetes packages

2. **Master Role**:
   - Initializes Kubernetes control plane
   - Deploys Flannel CNI
   - Generates worker join command
   - Sets up kubeconfig

3. **Worker Role**:
   - Joins nodes to cluster using generated token
   - Implements idempotent join operation

## Deployment Steps

1. **Clone Repository**:
git clone https://github.com/<your-repo>/kubernetes-ansible.git
cd kubernetes-ansible

2. **Configure Inventory** (`inventory.ini`):
[master]
master-node ansible_host=52.91.40.4 ansible_user=ubuntu

[workers]
worker1 ansible_host=3.88.100.244 ansible_user=ubuntu
worker2 ansible_host=13.218.86.150 ansible_user=ubuntu

[all:vars]
ansible_ssh_private_key_file=~/path/to/your-key.pem

3. **Customize Variables** (Edit `group_vars/main.yaml` if needed)

4. **Execute Deployment**:
ansible-playbook -i inventory.ini playbook.yaml

## Verification

### Connect to the master instance and verify everything is running 

1. **Check Node Status**

```kubectl get nodes```


2. **Check Pod Status**

```kubectl get pods -A```

![alt text](<Screenshot 2025-06-27 at 4.59.05 PM.png>)

### Working Screenshots 

![alt text](<Screenshot 2025-06-27 at 4.59.21 PM.png>)

![alt text](<Screenshot 2025-06-27 at 4.49.46 PM.png>)

#### Note: All system pods including kube-flannel-ds-* should be Running


---

## Troubleshooting

### Common Issues

- **Nodes in `NotReady` State**:
- Check Flannel pods: `kubectl get pods -n kube-system -l app=flannel`
- Verify firewall rules
- Check kubelet logs: `journalctl -u kubelet`

- **Join Command Fails**:
- Ensure token is valid (24h by default)
- Check network connectivity
- Confirm containerd is running: `systemctl status containerd`

- **Package Installation Issues**:
- Ensure APT repositories are reachable
- Check `/etc/apt/keyrings/*.asc` for keys

### Diagnostic Commands

```kubectl get events --sort-by='.metadata.creationTimestamp'```
```systemctl status kubelet```
```kubectl run --image=alpine network-test -- ping google.com```


---

## Maintenance

- **Adding Workers**:
  1. Add new worker to `inventory.ini`
  2. Re-run playbook or worker role.

- **Upgrading Kubernetes**:
  1. Update `k8s_version` in `group_vars/main.yaml`
  2. Re-run the playbook.

---

## Best Practices

- **Security**: Rotate join tokens, use private networking, implement network policies.
- **Reliability**: Take etcd backups, use multi-master for HA, set pod resource limits.
- **Monitoring**: Deploy Prometheus/Grafana, enable Kubernetes dashboard, aggregate logs with EFK.

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Authors & Credits

- [Chandramani]
- Based on best practices from the Kubernetes and Ansible communities.

---


## Architecture 

![alt text](ansible-kubernetes.webp)