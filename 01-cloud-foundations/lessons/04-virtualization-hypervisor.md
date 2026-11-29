# Lesson 04 — Virtualization & Hypervisor

## Core concepts
Virtualization abstracts physical resources into isolated execution environments. A VM has virtual hardware and its own guest OS and kernel. A hypervisor manages CPU scheduling, memory mappings, I/O isolation and VM lifecycle. Type 1 runs directly on hardware; Type 2 operates through a host OS (a simplified classification).

## CPU and allocation
Physical sockets contain cores; SMT can expose multiple logical processors per core. A vCPU is a virtual processor, not necessarily a dedicated physical core. Performance depends on CPU architecture and workload.

Example: 2 sockets × 8 cores × 2 threads = 32 logical CPUs. Allocating 48 vCPUs yields an overcommit ratio of 1.5:1. Allocation is not utilization. Contention can increase scheduling wait and latency. This example does not imply AWS uses this overcommit ratio.

## VM versus container
VMs have separate guest kernels. Ordinary Linux containers share the host Linux kernel. Namespaces isolate resource views; cgroups account for and limit resource consumption. Docker Desktop on Windows may run Linux containers inside a Linux VM.

## Failure domains
```mermaid
flowchart TD
  LB[Load balancer] --> A[VM A]
  LB --> B[VM B]
  A --> H[Shared physical host]
  B --> H
```
Multiple VMs on one host do not eliminate host failure. Distribute replicas across independent failure domains, configure health checks and failover, and test recovery. Replication is not a substitute for backups.

## AWS mapping
EC2 provides virtual compute and also offers bare-metal options. AWS Nitro uses specialized hardware and a lightweight hypervisor to offload infrastructure functions. Multi-AZ deployments, ALB, Auto Scaling, stateless applications and database failover can improve availability when configured appropriately. Multi-AZ is not Multi-Region.

## Local lab
Run on Windows PowerShell with Docker Desktop in Linux container mode:
```powershell
Get-CimInstance Win32_Processor | Select-Object Name,NumberOfCores,NumberOfLogicalProcessors,VirtualizationFirmwareEnabled
wsl --list --verbose
docker info --format "OS={{.OSType}} CPU={{.NCPU}} RAM={{.MemTotal}}"
docker run -d --name lab-a --cpus=1 --memory=128m alpine sleep 3600
docker run -d --name lab-b --cpus=2 --memory=256m alpine sleep 3600
docker inspect lab-a --format "CPU={{.HostConfig.NanoCpus}} RAM={{.HostConfig.Memory}}"
docker stats --no-stream lab-a lab-b
docker exec lab-a uname -r
docker exec lab-b uname -r
docker rm -f lab-a lab-b
```

## Acceptance criteria
- Record physical cores and logical processors.
- Record Docker Engine resources and container limits.
- Explain why CPU limits are not dedicated cores.
- Compare kernel versions and explain shared-kernel architecture.
- Save actual command output in the lab README and clean up containers.

Lab execution and evidence collection remain pending.
