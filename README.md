# Kubernetes Cluster Automation with Ansible

## Overview

This repository contains Ansible automation for provisioning and configuring a Kubernetes cluster running on Debian 13 virtual machines.

The project automates node preparation, container runtime configuration, Kubernetes installation, control plane initialization, worker node joining, and cluster validation.

It also includes a dedicated playbook for controlled worker node removal.

The infrastructure is hosted on XenServer virtual machines and provisioned separately using Terraform.

## Architecture

The project uses the following infrastructure:

| Node | Role | Operating System |
|---|---|---|
| `k8s-master` | Kubernetes control plane | Debian 13 |
| `k8s-worker1` | Kubernetes worker | Debian 13 |
| `k8s-worker2` | Kubernetes worker | Debian 13 |

### Technology Stack

- **Ansible** — configuration management and orchestration
- **Kubernetes** — container orchestration
- **containerd** — container runtime
- **Flannel** — Kubernetes pod networking
- **Debian 13** — operating system
- **XenServer** — virtualization platform
- **Terraform** — virtual machine provisioning
- **GitHub Actions** — automation workflow execution

## Repository Structure

```text
.
├── ansible.cfg
├── inventory/
│   ├── group_vars/
│   │   └── kubernetes.yml
│   ├── host_vars/
│   │   ├── k8s-master.yml
│   │   ├── k8s-worker1.yml
│   │   └── k8s-worker2.yml
│   └── kubernetes.yml
├── playbooks/
│   ├── remove-worker.yml
│   └── site.yml
└── roles/
    ├── common/
    ├── kernel/
    ├── containerd/
    ├── kubernetes_repo/
    ├── kubernetes/
    ├── control_plane/
    ├── flannel/
    ├── worker/
    ├── node_removal/
    └── validation/
```

## Ansible Design

The project follows a role-based structure to keep automation modular and maintainable.

Each role is responsible for a specific part of the cluster configuration.

| Role | Responsibility |
|---|---|
| `common` | Common node configuration |
| `kernel` | Kernel modules and system settings required by Kubernetes |
| `containerd` | Container runtime installation and configuration |
| `kubernetes_repo` | Kubernetes package repository configuration |
| `kubernetes` | Installation and configuration of Kubernetes components |
| `control_plane` | Kubernetes control plane initialization |
| `flannel` | Pod network deployment |
| `worker` | Joining worker nodes to the cluster |
| `node_removal` | Controlled worker node removal |
| `validation` | Cluster health and node validation |

## Inventory

The inventory is organized into logical groups:

- `kubernetes` — all cluster nodes
- `control_plane` — control plane nodes
- `workers` — worker nodes

Host-specific configuration is stored in `host_vars`, while shared Kubernetes configuration is maintained in `group_vars`.

## Prerequisites

Before running the playbooks, ensure that:

- Ansible Core is installed on the control machine.
- SSH connectivity to all Kubernetes nodes is configured.
- The `ansible` user exists on target nodes.
- The Ansible user has passwordless sudo privileges.
- SSH private key authentication is configured.
- All virtual machines are reachable over the network.

## Deployment

Run the main playbook to configure the cluster:

```bash
ansible-playbook playbooks/site.yml
```

### Configure a Specific Node

Use Ansible's `--limit` option to target a specific host:

```bash
ansible-playbook playbooks/site.yml --limit k8s-worker1
```

### Syntax Check

Validate playbook syntax without executing tasks:

```bash
ansible-playbook playbooks/site.yml --syntax-check
```

## Worker Node Management

The repository includes a dedicated playbook for removing worker nodes.

The target nodes are supplied through the `nodes_to_remove` variable.

Example — remove a single worker:

```bash
ansible-playbook playbooks/remove-worker.yml \
  -e '{"nodes_to_remove":["k8s-worker1"]}'
```

Example — remove multiple workers:

```bash
ansible-playbook playbooks/remove-worker.yml \
  -e '{"nodes_to_remove":["k8s-worker1","k8s-worker2"]}'
```

The removal workflow is intended to perform the following operations:

1. Validate the requested worker nodes.
2. Drain selected nodes.
3. Reset Kubernetes configuration on selected nodes.
4. Remove the nodes from the Kubernetes cluster.
5. Verify that the nodes are no longer registered.

**Warning:** Worker removal is a destructive operation. Always verify the target list before executing it.

## GitHub Actions Integration

The project supports execution through GitHub Actions using a self-hosted runner.

This allows infrastructure configuration and worker node management to be triggered through repository workflows.

Sensitive credentials, including the SSH private key, are stored in GitHub Actions Secrets rather than committed to the repository.

Destructive operations should be protected with an approval step using GitHub Environments.

## Validation

After deployment, verify the cluster state from the control plane:

```bash
kubectl get nodes -o wide
```

Check system workloads:

```bash
kubectl get pods -A
```

Check the cluster information:

```bash
kubectl cluster-info
```

All expected nodes should report a `Ready` status.

## Security Considerations

- SSH key authentication is used for Ansible connectivity.
- Sensitive credentials are stored outside the repository.
- Privileged operations use Ansible privilege escalation.
- Worker removal is restricted to the worker inventory group.
- GitHub Actions production operations should require manual approval.


