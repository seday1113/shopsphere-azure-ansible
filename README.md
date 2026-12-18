# ShopSphere Azure DevSecOps - Ansible Automation

## Overview

Automated configuration management and Kubernetes
cluster provisioning for the ShopSphere microservices
DevSecOps lab hosted on Microsoft Azure.

## Infrastructure

- Azure Ubuntu 24.04 LTS VM
- 4 vCPUs and 16 GiB RAM
- Terraform-provisioned infrastructure
- SSH key-based authentication
- Ansible reusable roles

## Verified Software Versions

| Component | Version |
|---|---|
| Docker Engine | 29.10.2 |
| Kind CLI | v0.33.0 |
| Kubernetes | v1.35.8 |
| kubectl | v1.35.8 |
| Helm | v4.3.3 |

## Kubernetes Architecture

- One control plane node
- Three worker nodes
- Docker-based Kind cluster
- containerd runtime inside Kubernetes nodes
- Kindnet CNI
- Local Path Provisioner

This is a single-host learning environment,
not a physically highly available production cluster.

## Ansible Roles

- common: Linux prerequisites and time synchronization
- docker: Docker installation and configuration
- kind: Kind installation and cluster provisioning
- kubectl: Kubernetes CLI installation
- helm: Helm installation

## Usage

Copy the example inventory:

    cp inventories/shared/hosts.example.yml inventories/shared/hosts.yml

Update the inventory with your server address
and SSH authentication details.

Verify connectivity:

    ansible kind_servers -m ping

Configure the server:

    ansible-playbook playbooks/configure-kind.yml

Create the Kubernetes cluster:

    ansible-playbook playbooks/create-cluster.yml

## Security Practices

- SSH key-based authentication
- SSH host key verification
- Version-pinned Kind, kubectl and Helm installations
- Binary and archive SHA256 checksum verification
- Kubernetes API bound to loopback
- Local inventory and credentials excluded from Git

Docker group access is restricted to authorized users
because it provides effectively root-level privileges.

## Validation

- Ansible syntax validation
- Check mode and diff
- Common and Docker role idempotency verification
- Four Kubernetes nodes verified Ready
- Fifteen system pods verified Running

## Planned Maintenance Activities

- Linux security patching
- Controlled software version upgrades
- Kubernetes cluster recreation and workload migration
- Persistent data backup and restore
- Production troubleshooting scenarios

## Project Repositories

- shopsphere-azure-infra
- shopsphere-azure-ansible
- shopsphere-azure-microservices
- shopsphere-azure-gitops
