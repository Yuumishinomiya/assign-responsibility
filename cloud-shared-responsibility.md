# Cloud shared responsibility

Who maintains the hardware, controls access, and patches the operating system? This comparison uses a standard Azure virtual machine and Azure SQL Database as examples. The customer is the organization using the service. Microsoft is the cloud provider.

| Responsibility | Virtual machine (IaaS) | Fully managed database (PaaS) |
| --- | --- | --- |
| Physical hardware maintenance | **Provider** | **Provider** |
| Permissions for customer accounts and applications | **Customer** | **Customer** |
| Guest operating system (OS) patching | **Customer** | **N/A** — the customer has no guest OS to administer. The provider patches the underlying OS. |

## Why the assignments differ

**Hardware.** The provider operates the physical servers behind both services. If a physical drive fails, the provider handles its replacement.

**Account permissions.** The customer decides who may use each service and what each identity can do. On a VM, this might mean granting administrator access to a system engineer. In a database, it might mean allowing a reporting app to read selected tables while preventing it from changing records.

**Guest OS patching.** A guest OS is the copy of Linux or Windows running inside a virtual machine. With infrastructure as a service (IaaS), the customer is responsible for keeping that OS updated, even when updates run automatically. With platform as a service (PaaS), the provider runs and patches the operating system beneath the database.

## Apply it to a notes app

Suppose a team runs its notes app on a Linux VM and stores drafts in a managed database. When a Linux security update arrives, the team checks that its VM received the patch. The provider handles OS updates for the database service. If the team later gives a reporting app permission to read private drafts, the team must review and correct that permission.

## Cloud infrastructure and virtualization

A physical server supplies processing power, memory and storage. A **hypervisor** divides those resources among virtual machines (VMs). Each VM runs a **guest operating system** such as Linux or Windows. Several VMs can share a physical server and still require separate updates.

A **virtual network** connects resources and controls which traffic can reach them. **Storage** holds the data. A notes app might keep text in a database and photos in object storage. A **managed database** lets the team use a database engine while the provider operates the underlying machines.

**Security of the cloud** covers the provider’s facilities, equipment and virtualization layer. **Security in the cloud** includes the customer’s access decisions, configuration and software. To assign a task, identify the exact component first. “Patch Linux” has different owners depending on where Linux runs.

## How the service model changes ownership

| Layer or decision | IaaS · Infrastructure as a Service | PaaS · Platform as a Service | SaaS · Software as a Service |
| --- | --- | --- | --- |
| Example | Amazon EC2 | Azure App Service with a built-in runtime | Microsoft 365 |
| What the customer uses | A virtual machine | A platform for deploying code | A finished application |
| Hardware and virtualization | Provider | Provider | Provider |
| Operating system | Customer manages the guest OS | Provider | Provider |
| Runtime and libraries | Customer | Provider maintains the built-in runtime. Customer maintains bundled dependencies. | Provider |
| Application code | Customer | Customer | Provider maintains the product |
| User permissions and data sharing | Customer | Customer | Customer |

**What changes for a notes app?** On a VM, the team updates Linux and the app. On a managed application platform, the team updates its code and dependencies. With a hosted notes product, the team still decides who can open a shared notebook.

## AWS example · Running a database on EC2 or using RDS

Assume the team installs PostgreSQL on an Amazon EC2 VM in the first case and uses standard Amazon RDS for PostgreSQL in the second.

| Task | Self-managed PostgreSQL on EC2 | Standard RDS for PostgreSQL |
| --- | --- | --- |
| Replace hardware and maintain the hypervisor | AWS | AWS |
| Patch the operating system | Customer patches the guest OS | AWS patches the underlying OS. The customer reviews maintenance notices. |
| Install the database engine | Customer installs PostgreSQL | AWS provisions the selected engine |
| Upgrade the engine | Customer tests and runs upgrades | AWS runs the upgrade. The customer plans compatibility tests, version choices and timing within service rules. |
| Configure network access | Customer sets network rules and the VM firewall | Customer controls database connectivity and security groups |
| Grant data access | Customer assigns database roles | Customer assigns database roles |
| Back up and recover data | Customer sets up backups, monitors them and tests restores | AWS runs enabled automated backups. The customer sets retention and tests restores. |
| Review application access | Customer checks app permissions and logs | Customer checks app permissions and available database logs |

**Why “N/A” appears in the assignment.** If a question asks who patches the underlying RDS operating system, answer **AWS**. If it asks who patches a customer-managed guest OS on RDS, answer **N/A**. The customer has no guest OS to administer in that service.

## Identity and access management (IAM)

**Authentication** establishes who is making a request. **Authorization** determines whether that identity may perform an action on a resource. A person can sign in successfully and still lack permission to read a private note.

| Term | Meaning in practice |
| --- | --- |
| IAM user | An identity created within an AWS account that can have long-term credentials. |
| IAM role | An identity that a person or service can assume to obtain temporary credentials. |
| Policy | Rules that allow or deny actions on specified resources, sometimes under particular conditions. |
| Multi-factor authentication (MFA) | Requires proof from more than one factor, such as a password and a hardware security key. |
| Role-based access control (RBAC) | Groups permissions by job function, such as reader or administrator. |
| Least privilege | Grants only the actions and resources required for a task. |

**Three permission checks in one app.** The notes backend runs on EC2. Its IAM role can read attachments from a designated Amazon S3 location. Its database account has permission to query specific tables in RDS. The app must also check that the signed-in person may open the particular note they requested. Each check answers a different question.

## Patch management

A **vulnerability** is a weakness. A **security patch** is a software change that addresses one or more weaknesses. A **CVE ID** identifies a publicly recorded vulnerability. A **CVSS score** describes its severity. Teams also consider exposure, business impact and evidence of exploitation when deciding what to patch first.

1. Identify affected software, versions and the person or team responsible.
2. Check available fixes and whether the vendor still supports the version. End-of-life software may require migration.
3. Test the update and plan recovery if it causes problems.
4. Apply the fix during a suitable maintenance window, the scheduled period for service changes.
5. Verify the installed version and check that the application still works.

**Worth remembering.** A scheduled update can fail. On a customer-managed VM, the customer still needs to confirm that the fix took effect.

## Five scenarios for the notes app

| Situation | Who acts and why? |
| --- | --- |
| A physical drive fails in the cloud data centre. | AWS replaces the hardware because it operates the physical host. |
| A scheduled Linux patch fails on the EC2 instance. | The customer investigates and verifies the guest OS update. |
| A reporting role can delete S3 attachments. | The customer removes unnecessary permissions from the role. |
| RDS announces an underlying OS update. | AWS performs the update. The customer checks the maintenance window and plans for any interruption. |
| The database accepts connections from a wider network than intended. | The customer reviews the network rules and limits access to approved sources. |

## Five-hour study plan and search terms

| Topic | Search phrase | Time |
| --- | --- | ---: |
| Infrastructure | `virtualization hypervisor host vs guest OS explained` | 40 min |
| Service models | `IaaS PaaS SaaS responsibility matrix examples` | 40 min |
| Shared responsibility | `security of the cloud vs security in the cloud AWS` | 50 min |
| Database ownership | `self-managed PostgreSQL on EC2 vs RDS maintenance backups` | 60 min |
| Identity and access | `AWS IAM users roles policies least privilege` | 45 min |
| Patch management | `guest OS patch management CVE CVSS verification` | 30 min |
| GitHub notes | Rebuild the three-row assignment table from memory and check the five scenarios. | 35 min |
| **Total** | | **300 min** |

## Study tracker

**Additional task** — Compare backups, access permissions and patching on EC2 and RDS. For each scenario above, identify who performs the work and what the customer still needs to verify.

**Notes / answer** — The provider maintains physical hardware for both services. The customer controls user and application permissions in both. The customer patches a VM’s guest OS. For a fully managed database, guest OS patching is N/A for the customer because the provider maintains the underlying OS.

## Further reading

- [Microsoft Learn — Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
- [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS IAM concepts](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Amazon RDS maintenance and updates](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Maintenance.html)
- [Amazon RDS automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [AWS Cloud Practitioner Essentials](https://aws.amazon.com/training/digital/aws-cloud-practitioner-essentials/)

