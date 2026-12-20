# Virtualization & Containers

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Virtualization detection | Identify VM or container environment | `systemd-detect-virt, lscpu` | Confirm whether a Linux host runs in a VM or container. |
| KVM/libvirt | Inspect and manage VMs | `virsh, virt-install` | Manage disposable lab virtual machines where libvirt is installed. |
| Docker inventory | List containers and images | `docker ps, docker ps -a, docker images` | Inspect application containers after deployment. |
| Docker logs | Read container logs | `docker logs` | Investigate errors emitted by a containerized application. |
| Docker execution | Run commands inside container | `docker exec` | Inspect configuration or processes inside a running lab container. |
| Docker inspection | Inspect container configuration | `docker inspect` | Check environment, mounts, networking and restart policy. |
| Docker storage | Inspect volumes | `docker volume ls, docker volume inspect` | Verify persistent data volumes used by containers. |
| Docker networking | Inspect container networks | `docker network ls, docker network inspect` | Troubleshoot communication between application containers. |
| Kubernetes node runtime | Inspect runtime and workloads | `crictl, kubectl` | Inspect container runtime state and Kubernetes workloads where configured. |

## Lab record
- Date:
- Linux distribution/version:
- Lab environment:
- Commands practised:
- Expected result:
- Actual result:
- Troubleshooting notes:
- Evidence/screenshot:

## Safety
Practise destructive operations only on disposable VM disks and test accounts. Review command manuals and verify target paths/devices before changes.
