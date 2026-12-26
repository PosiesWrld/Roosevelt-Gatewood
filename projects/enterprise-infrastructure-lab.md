# Enterprise hybrid cloud & infrastructure lab

[Public project repository](https://github.com/PosiesWrld/enterprise-infrastructure-lab)

**Status:** Ongoing hands-on lab · Azure, Windows Server, Entra ID, Linux

## Objective

Recreate essential enterprise infrastructure capabilities in a controlled environment: hybrid identity, segmented cloud networking, compute and storage administration, access controls, and incident troubleshooting.

## Documented implementation

| Layer | Work completed |
|---|---|
| On-premises systems | Windows Server 2025, AD DS and DNS, domain-joined Windows client, organizational units, security groups and Group Policy |
| Identity | Microsoft Entra Cloud Sync, password hash synchronization, gMSA, and scoped pilot identity provisioning |
| Cloud networking | Azure VNets and subnet segmentation, NSGs, VNet peering, private DNS and NAT Gateway |
| Compute | Windows Server and Ubuntu VMs, controlled RDP and SSH access |
| Storage | Azure managed disks and Linux disk administration; storage accounts and access controls |
| Diagnostics | Azure Network Watcher, effective route inspection, PowerShell, Linux CLI tools and provisioning logs |

## Selected investigations

- **Routing and access:** Isolated a test user-defined route that disrupted RDP by inspecting the effective routes and identifying the broken return path; removed the test route to restore connectivity.
- **Identity synchronization:** Diagnosed pilot provisioning failures through synchronization logs and corrected the organizational-unit scope.
- **DNS:** Distinguished IP connectivity from name resolution; linked a private DNS zone and created a record to enable cross-VNet resolution.
- **Private egress:** Validated that a VM without a dedicated public IP could access the internet through NAT Gateway.

## Architecture boundary

On-premises identity synchronization and the Azure network labs represent distinct infrastructure capabilities. The existing Windows and Linux Azure lab environments are separate; cross-tenant private network connectivity has not been implemented in the public documentation.

See the [project's README](https://github.com/PosiesWrld/enterprise-infrastructure-lab) for architecture diagrams, troubleshooting records and implementation details.

## Next development

- Expand repeatable provisioning, configuration automation and operational runbooks.
- Add Red Hat Enterprise Linux, container workloads, monitoring, logging and recovery.
- Build toward a broader hybrid infrastructure and reliability platform.

Only sanitized, lab-owned information is suitable for publication. Employer systems, internal screenshots, credentials and sensitive configuration details are intentionally excluded.
