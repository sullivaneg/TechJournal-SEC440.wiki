# Objective
To verify access to all VMs in the GOAD environment, install and configure sysmon on all Windows systems, install and configure Velociraptor on the Ubuntu VM and deploy Velociraptor to all Windows VMs.

# Verify Access to the GOAD Environment
| Name | IP | Type |
| -------- | -------- | -------- |
| DC-01 (KINGSLANDING)  | 10.2.10.10 | GOAD - Windows |
| DC-02 (WINTERFELL)  | 10.2.10.11  | GOAD - Windows |
| DC-03 (MEEREEN) | 10.2.10.12 | GOAD - Windows |
| SRV02 (CASTELBLACK) | 10.2.10.22 | GOAD - Windows |
| SRV03 (BRAAVOS) | 10.2.10.23 | GOAD - Windows |
| GOAD-kali | 10.2.10.243 | Kali Box - Threat Actor System |
| DESKTOP-VOERISD | 10.2.10.102 | Windows 11 Client |
| Ubuntu | 10.2.10.237 | Ubuntu Box |

# Install Sysmon and Configure Logging
These are the steps to follow for all my Windows Machines.
1. Install Sysmon executable and configuration file
