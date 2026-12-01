# Lift & Shift Migration: AWS to Azure with Terraform and Azure Migrate

Moving a running Windows Server from AWS EC2 to Azure. I built both clouds with Terraform from my PC, then used Azure Migrate to discover, assess, replicate, test and cut over the server.

**Video walkthrough:** [Loom – AWS to Azure Migration Lab](https://www.loom.com/share/06f5448dfb4940d08986754f81430198)

![Architecture diagram](architecture.png)

## The Business Problem This Lab Solves

Companies often end up with workloads in more than one cloud through mergers, cost decisions or a move to standardize on one provider. Moving a production server is risky. If the move is done by hand, the server can be undersized, cost more than planned or go down during cutover, and nobody can prove it will work until it is live.

A team moving a server needs to:

- Know what it has and whether it will run in the new cloud before moving it
- Know what it will cost each month
- Copy the server while it keeps running, so users are not affected
- Test the copy before the real cutover
- Build the supporting infrastructure in a repeatable way, not by clicking through two portals

## How This Lab Solves It

| Business challenge | Solution in this lab | Proof |
|---|---|---|
| Repeatable infrastructure in two clouds | Terraform `aws-side` (VPC, security group, IAM, EC2) and `azure-side` (resource groups, VNet, storage, NSGs, both appliance VMs), run from my PC | [EC2 over RDP](screenshots/02-ec2-rdp-desktop.png), [Azure Terraform outputs](screenshots/03-azure-terraform-outputs.png) |
| Know what is running in AWS | Azure Migrate discovery appliance connected to EC2 over WinRM | [Server discovered](screenshots/17-server-discovered-inventory.png) |
| Know if it will run in Azure and what it costs | Azure Migrate assessment (lift and shift) | [Ready, $41.78/month estimate](screenshots/19-assessment-cost-readiness.png) |
| Copy the server without taking it down | Replication appliance and Mobility agent, continuous replication | [Replication Healthy](screenshots/48-replication-healthy.png) |
| Prove it works before cutover | Test migration into the target resource group, then cleanup | [Test migration succeeded](screenshots/50-test-migration-succeeded.png), [test VM Available](screenshots/52-test-vm-resource-health.png) |
| Complete the move | Migrate (cutover) to `rg-migrate-target-timothy` | [Failover completed](screenshots/54-failover-completed.png), [migrated VM](screenshots/55-migrated-vm-target-rg.png) |

## Repository Contents

| Path | What it is |
|---|---|
| `aws-side/` | Terraform for the AWS source: VPC, subnet, route table, security group, IAM role, policy, instance profile, service user and the Windows Server 2022 EC2 instance |
| `azure-side/` | Terraform for Azure: source and target resource groups, VNet and subnet, storage account, Log Analytics workspace, Recovery Services vault, NSGs, discovery appliance VM, replication appliance VM with a 700 GB cache disk |
| `*/terraform.tfvars.example` | The variables to set locally. My real `terraform.tfvars` files hold passwords, so `.gitignore` keeps them, along with state files, out of the repo |
| `screenshots/` | Build evidence, with IPs, IDs, keys, passwords and email blurred |

Before publishing, I replaced the appliance and EC2 public IPs in the security rules with variables (`discovery_appliance_ip`, `replication_appliance_ip`, `source_vm_public_ip`). The rules still allow only those single IPs (/32). Everything else is the code I ran.

## What I Used

- **Terraform** (AWS and AzureRM providers), run from my Windows PC in PowerShell
- **AWS:** EC2 (Windows Server 2022), VPC, security groups, IAM, AWS CLI
- **Azure:** Azure Migrate (discovery, assessment, migration), Recovery Services vault, VMs, managed disks, VNet, NSGs, storage, Quotas, Microsoft Entra ID, Azure CLI
- **Windows Server:** PowerShell, WinRM, Windows Firewall, SMB, Azure Site Recovery Mobility agent

## Build Walkthrough

### 1. Deploy the AWS side with Terraform

From my PC I set up the AWS CLI (`aws configure`, us-east-1) as the IAM user `terraform-migrate-lab`, then ran `terraform init`, `plan` and `apply` in the `aws-side` folder. It built a VPC, a security group, an IAM role and service user for Azure Migrate, and a Windows Server 2022 EC2 instance (`ec2-migrate-source-timothy`). The first apply failed four times (see Troubleshooting #1–#4).

![aws-side terraform.tfvars](screenshots/01-aws-tfvars-ami-instance-type-fix.png)

The `terraform.tfvars` after the fixes: the corrected `windows_ami` variable name and the Free Tier eligible `m7i-flex.large` instance type. The password is blurred.

![RDP to the EC2 instance](screenshots/02-ec2-rdp-desktop.png)

I connected to the new EC2 server over RDP as Administrator to confirm it was up. This is the server I migrated.

### 2. Deploy the Azure side with Terraform

In the `azure-side` folder I ran Terraform again from my PC. It built the source and target resource groups (`rg-migrate-source-timothy`, `rg-migrate-target-timothy`), the VNet `vnet-migrate-timothy` with subnet `snet-migrate`, the storage account `stmigratetimothy`, a Log Analytics workspace, a Recovery Services vault, NSGs, and the discovery and replication appliance VMs.

![Azure Terraform outputs](screenshots/03-azure-terraform-outputs.png)

The `terraform output` values after the Azure apply: the project, vault, storage account, resource groups and VNet names.

Terraform tags the Azure resources with `project = azure-migrate-lab` and `managed_by = terraform` from a `tags` variable (you can see them on the target resource group in later screenshots). On AWS, the VPC, EC2 instance and IAM resources carry a `project` tag, and the network resources carry `Name` tags.

### 3. Create the Azure Migrate project

I created `migrate-project-timothy` in the portal. At first I opened Azure Database Migration Service by mistake. That service is for databases only, and Azure Migrate is the one for servers.

![Wrong service first](screenshots/04-wrong-service-database-migration.png)

![Migrate project created](screenshots/05-migrate-project-created.png)

The new portal lists the project under Azure Catalyst, All projects, in `rg-migrate-source-timothy`.

### 4. Set up the discovery appliance

I chose **Discover → Using appliance → Physical or other (AWS, GCP, Xen...)**, named the appliance `mirgatetim` (names must be 14 characters or fewer) and generated a project key.

![Discovery options](screenshots/06-start-discovery-options.png)

![Project key generated](screenshots/07-appliance-key-generated.png)

The key was created. It is blurred here because it contains subscription details.

![Appliance unregistered](screenshots/08-appliance-unregistered.png)

The appliance showed as **Unregistered** until I installed and configured it on the appliance VM.

The first installer I downloaded was an old 2022 build, and it failed (Troubleshooting #8). I replaced it with the current one.

![Old installer files](screenshots/09-old-appliance-installer-files.png)

![Appliance configuration manager](screenshots/10-appliance-config-manager-prereqs.png)

The configuration manager on the appliance passed its connectivity and time checks, and then I pasted in the key. The Azure login was blocked at first (Troubleshooting #9).

![Login blocked](screenshots/11-azure-login-blocked.png)

![Error 530035](screenshots/12-error-530035-details.png)

### 5. Discover the EC2 server

I added the EC2 Windows credential (`ec2winadmin`) and the EC2 public IP as a discovery source. Validation failed twice, first because port 5985 was blocked and then because the source was added on HTTPS port 5986 (Troubleshooting #10 and #11).

![Validation failed on 5986](screenshots/13-discovery-validation-failed-5986.png)

![Port 5985 test True](screenshots/14-winrm-5985-port-test-true.png)

After I opened WinRM 5985 to the appliance only, `Test-NetConnection` from the appliance returned `TcpTestSucceeded : True`.

![Validation successful](screenshots/15-discovery-validation-successful.png)

![Discovery initiated](screenshots/16-discovery-initiated.png)

![Server discovered](screenshots/17-server-discovered-inventory.png)

Azure Migrate listed the EC2 server `EC2AMAZ-ADBME9F` (Windows Server, found through the appliance) in All inventory.

### 6. Assess the server

I created the assessment `aws-ec2-assessment` (Azure VM, East US, performance-based sizing).

![Assessment ready](screenshots/18-assessment-ready.png)

![Cost and readiness](screenshots/19-assessment-cost-readiness.png)

![Server detail](screenshots/20-assessment-server-detail.png)

Results:

- 1 server, Ready, migration strategy Rehost
- Estimated $41.78/month: compute 24.5, storage 2.4, security 14.88
- Recommended size Standard_D2ls_v5

Performance coverage was only 2% because the appliance had collected just a few minutes of data. My subscription had 0 quota for that size family, so I used Standard_E2bds_v5 for the migrated VM.

### 7. Set up the replication appliance

When I started a migration, the portal said no replication appliance was registered. I generated a replication key, which created the replication artifacts in the source resource group.

![No replication appliance](screenshots/21-no-replication-appliance-banner.png)

![Key deployment complete](screenshots/22-replication-key-deployment-complete.png)

I ran the replication installer (DRInstaller.ps1) on the replication VM. It first stopped because it needs 600 GB of free space, so I added a 700 GB data disk in Terraform as the F: cache drive (Troubleshooting #12).

![Installer completed](screenshots/23-replication-installer-completed.png)

The configuration manager then failed its CPU check, first at 1 core and then at 4 cores. It counts physical cores, and it wants 8. I rebuilt the VM with Terraform as Standard_F8als_v6, which has 8 physical cores and uses the Gen2 image, then reinstalled (Troubleshooting #13–#15).

![CPU check 1 core](screenshots/24-cpu-validation-1-core.png)

![CPU check 4 cores](screenshots/25-cpu-validation-4-cores.png)

![D4_v2 not available](screenshots/26-d4v2-size-not-available.png)

![Installer completed on F8als_v6](screenshots/27-installer-completed-f8als.png)

After the rebuild, prerequisites and appliance components both passed. On the connectivity step, which defaulted to FQDN `repl-timothy` on port 9443, I picked **NAT IP** with the appliance's public IP. The EC2 server reaches the appliance over the internet and can't resolve that name. I also added an NSG rule for 9443 from the EC2 public IP only.

![Connectivity 9443](screenshots/28-replication-connectivity-9443.png)

![Registered with vault](screenshots/29-replication-appliance-registered-vault.png)

The replication appliance registered with the Recovery Services vault that Azure Migrate created.

I added the EC2 server with the `ec2winadmin` credential. It failed until I opened ports 135, 445, 5985 and 49152–65535 from the replication appliance's IP only (Troubleshooting #16).

![Physical server credentials](screenshots/30-physical-server-credentials.png)

![Add server success](screenshots/31-add-server-success.png)

![Appliance configuration complete](screenshots/32-appliance-configuration-complete.png)

![Discovery appliance registered](screenshots/33-discovery-appliance-registered.png)

All six configuration sections were green and showed "Completed appliance configuration successfully." The discovery appliance shows Registered in the project.

### 8. Replicate the server

I filled in the replication settings:

- Target: East US, `rg-migrate-target-timothy`, `vnet-migrate-timothy` / `snet-migrate`
- Cache storage: `stmigratetimothy`
- Availability: no infrastructure redundancy
- Size and disk: Standard_E2bds_v5 with a 30 GB Standard HDD OS disk
- Tags: none

![Target settings](screenshots/34-replicate-target-settings.png)

![Compute size](screenshots/35-replicate-compute-size.png)

![Disks](screenshots/36-replicate-disks.png)

![Tags skipped](screenshots/37-replicate-tags-skipped.png)

I skipped tags on the migrated VM, disks and NICs because this is a lab. In production I would tag them (for example project, owner, environment, cost center) for cost tracking and ownership.

![Review](screenshots/38-replicate-review.png)

The first replication failed. The push install of the Mobility agent targeted the EC2 private IP, and there is no VPN between AWS and Azure (Troubleshooting #17).

![Replication failed](screenshots/39-starting-replication-failed.png)

![Error 310056](screenshots/40-error-310056.png)

![Job failed](screenshots/41-enable-replication-job-failed.png)

![Error 322008](screenshots/42-error-322008-private-ip.png)

I installed the Mobility agent by hand on the EC2 server. I copied the installer and config file over SMB with `New-PSDrive`, entering the password in a `Get-Credential` pop-up, then registered the agent with `UnifiedAgentConfigurator.exe`.

![Agent already running](screenshots/43-unified-agent-already-running.png)

![Config file created](screenshots/44-mobility-config-file-created.png)

![SMB copy credential prompt](screenshots/45-smb-copy-credential-prompt.png)

![Registered, exit code 0](screenshots/46-mobility-agent-registered-exit0.png)

The first registration returned exit code 41. I stopped replication on the failed item to clear the old record, ran the registration again, and it returned **Exit code: 0**.

![Job succeeded](screenshots/47-enable-replication-job-succeeded.png)

![Replication healthy](screenshots/48-replication-healthy.png)

I ran Replicate again with the same settings. All five job steps succeeded, and the server showed replication health **Healthy**.

### 9. Test migration

My regional vCPU quota was still full, because deallocated VMs still count against quota. I requested an increase for East US, and the limit was raised from 10 to 20 (Troubleshooting #18).

![vCPU quota](screenshots/49-vcpu-quota.png)

The Quotas page in the portal shows vCPU usage for the Falsv6 family.

![Test migration succeeded](screenshots/50-test-migration-succeeded.png)

![Test VM resources](screenshots/51-test-vm-resources.png)

![Test VM health Available](screenshots/52-test-vm-resource-health.png)

The test migration created `EC2AMAZ-ADBME9F-test` with its own disk and NIC in the target resource group. Resource health showed **Available**. I then ran Clean up test migration.

### 10. Migrate (cutover)

I ran Migrate with **Shut down source: No** because this is a lab.

![Migration started](screenshots/53-starting-migration-success.png)

![Failover completed](screenshots/54-failover-completed.png)

![Migrated VM](screenshots/55-migrated-vm-target-rg.png)

Server replication showed **Failover completed**. The migrated VM `EC2AMAZ-ADBME9F`, with its OS disk and NIC, is in `rg-migrate-target-timothy`. The test resources are gone after cleanup.

![Source EC2 still running](screenshots/56-aws-source-ec2-still-running.png)

The source EC2 instance was still running in AWS (m7i-flex.large), as expected since I didn't shut it down.

## Troubleshooting

Every issue below happened during my build.

| # | Step | Problem | Fix |
|---|---|---|---|
| 1 | AWS apply | `invalid value for name (cannot begin with sg-)` | AWS reserves `sg-`. Renamed the security group to `migrate-source-sg-${var.yourname}`. |
| 2 | AWS apply | AccessDenied on `iam:CreateRole`, `CreatePolicy`, `CreateUser` | The Terraform user only had EC2 and VPC access and couldn't grant itself more. I signed in to the AWS console as the account admin, went to IAM → Users → terraform-migrate-lab → Add permissions → Attach policies directly, and attached `IAMFullAccess`. Re-ran apply. |
| 3 | AWS apply | AMI lookup `empty result` | The default AMI wasn't valid in us-east-1. Looked up the current Windows Server 2022 AMI with `aws ec2 describe-images`. I had also typed `Windows_ami` with a capital W, which Terraform ignored, so I renamed it to `windows_ami`. |
| 4 | AWS apply | Instance type not eligible for Free Tier | Switched to `m7i-flex.large`, which the EC2 console listed as Free Tier eligible. |
| 5 | Azure apply | Vault soft delete cannot be false | Azure now requires soft delete. Set `soft_delete_enabled = true`. |
| 6 | Azure apply | Appliance OS disk 80 GB smaller than the 127 GB image | Set the OS disk to 127 GB. |
| 7 | Appliance resize | Can't resize between sizes with and without a temp disk | Kept the current size and continued. |
| 8 | Appliance install | `PowerShell-ISE` feature not valid | The installer was an old build. Downloaded the current unified installer and reran it. |
| 9 | Appliance login | AADSTS530035 blocked by security defaults | The appliance signs in through the Azure PowerShell device code flow, which security defaults blocked. Turned security defaults off temporarily to register. They get turned back on at teardown. |
| 10 | Discovery | WinRM call failed, port 5985 test False | The security group had no 5985 rule. Added TCP 5985 from the discovery appliance's IP (/32) in Terraform, then enabled PS Remoting and the WinRM firewall rule on EC2. Port test then returned True. |
| 11 | Discovery | Still failing after the port test passed | The source had been added on HTTPS 5986. Deleted it, turned the HTTPS slider off and re-added it. Validation successful. |
| 12 | Replication install | Needs 600 GB free space | Added a 700 GB managed data disk in Terraform and formatted it as F: (E: was taken). |
| 13 | Replication config | CPU check: only 1 core | The VM was Standard_E2bds_v5, not the planned size. |
| 14 | Resize | D8ds_v5 blocked, family quota 0 | Chose a different size family. |
| 15 | Replication config | CPU check: only 4 cores on an 8 vCPU size | The check counts physical cores, and most sizes run 2 vCPUs per core. Rebuilt as Standard_F8als_v6 (8 physical cores, Gen2 image `2022-datacenter-g2`), kept the cache disk and IP, and reinstalled. Also added NSG 9443 from the EC2 IP. |
| 16 | Add server | Validation failed, ports 135, 445 and 5985 False from the replication VM | Added security group rules for 135, 445, 5985 and 49152–65535 from the replication appliance's IP only. Re-added the server: Success. |
| 17 | Replicate | Errors 310056 and 322008: push install couldn't reach the source | Push install uses the EC2 private IP and there's no VPN. Installed the Mobility agent manually: copied files over SMB with `New-PSDrive`, created the config file in the appliance, and registered with `UnifiedAgentConfigurator.exe`. Exit code 41 cleared after I stopped replication on the failed item. Then exit code 0 and replication succeeded. |
| 18 | Test migration | Regional vCPU quota still full after deallocating VMs | Deallocated VMs still count against quota. Requested an increase for East US, raised from 10 to 20. |

## Skills Demonstrated

- Infrastructure as code across AWS and Azure with Terraform (variables, tfvars, outputs, rebuilds that replace a VM while keeping its data disk and IP)
- End-to-end server migration with Azure Migrate: discover, assess, replicate, test, migrate
- Network troubleshooting with `Test-NetConnection`, AWS security groups and Azure NSGs, keeping rules limited to single /32 IPs
- Azure capacity planning: VM sizes, physical cores vs vCPUs, Gen1 vs Gen2 images, quota requests
- Identity troubleshooting: IAM permissions, Entra security defaults
- Windows Server administration: WinRM, firewall rules, SMB file copy, disk setup, manual agent install
- Reading error codes and job logs to find the real cause instead of retrying

## Teardown (to run)

These steps aren't done yet:

1. In Azure Migrate → Server replication, **Stop replication** on EC2AMAZ-ADBME9F.
2. Destroy the AWS side from my PC:
   ```powershell
   Set-Location C:\Users\jacks\aws-to-azure-migrate\aws-side; terraform destroy
   ```
3. Delete the Azure resource groups (the target first, then the source, which holds the vault):
   ```powershell
   az group delete --name rg-migrate-target-timothy --yes; az group delete --name rg-migrate-source-timothy --yes
   ```
   If the vault blocks deletion, remove its replicated items and soft-deleted items first.
4. Remove `IAMFullAccess` from the `terraform-migrate-lab` IAM user.
5. Turn Microsoft Entra security defaults back on.

## Follow-Up Labs

- Connect AWS and Azure with a site-to-site VPN so push install and replication can use private IPs
- Migrate a multi-tier app (web and database) with dependency analysis and migration waves
- Add Azure Policy to require owner and cost-center tags on migrated resources
- Run the Terraform through a CI/CD pipeline with remote state
