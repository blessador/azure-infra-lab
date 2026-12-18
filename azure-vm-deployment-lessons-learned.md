# Azure VM Deployment Lab: Challenges and Solutions

## 1. Project overview

**Objective:** Deploy a small Azure environment containing Windows and
Linux virtual machines in the `rg-globalretail-prod-001` resource group,
using Azure CLI from Git Bash on Windows.

**Environment**

  Item                Value
  ------------------- ---------------------------------------------------
  Azure region        `eastus`
  Resource group      `rg-globalretail-prod-001`
  CLI environment     Git Bash on Windows
  Admin username      `azureuser`
  Subscription type   Azure for Students
  Main task           Deploy Windows 11, Windows Server, and Ubuntu VMs

> **Status note:** This document records the errors encountered and the
> corresponding fixes or next steps. A command being provided does not
> mean that its deployment was successfully completed. Verify each VM in
> Azure before marking it as deployed.

------------------------------------------------------------------------

## 2. Challenges encountered and solutions

### Challenge 1: Windows Server VM deployment failed because of VM-family quota

**What happened**

The initial Windows Server VM deployment failed with a `QuotaExceeded`
error referring to the `standardDSv5Family` vCPU quota.

The error indicated that the approved quota for that VM family was zero,
even though the subscription had regional vCPU capacity in other
families.

**Cause**

Azure applies quotas to both the overall regional vCPU pool and
individual VM families. Having available regional cores does not
guarantee that a particular VM family can be deployed.

**Solution**

Specify a VM size from a family with available quota instead of allowing
Azure CLI to select its default size. For example, the following size
was used in the revised Windows Server command:

``` bash
--size Standard_DS1_v2
```

Check size availability and restrictions before deploying:

``` bash
az vm list-skus \
  --location eastus \
  --resource-type virtualMachines \
  --query "[?name=='Standard_DS1_v2'].{Name:name,Restrictions:restrictions}" \
  -o json
```

**Lesson learned:** Always specify `--size` and check both regional and
VM-family quotas before creating a VM.

------------------------------------------------------------------------

### Challenge 2: Windows Server image name was not recognised

**What happened**

Using the shorthand image name `Win2025Datacenter` resulted in a
`ResourceNotFound` error.

**Cause**

The shorthand did not identify an available Marketplace image in the
required way.

**Solution**

Query the Marketplace for the publisher, offer, and available SKU:

``` bash
az vm image list-skus \
  --location eastus \
  --publisher MicrosoftWindowsServer \
  --offer WindowsServer \
  -o table
```

Then list versions for the selected SKU:

``` bash
az vm image list \
  --location eastus \
  --publisher MicrosoftWindowsServer \
  --offer WindowsServer \
  --sku 2025-datacenter-azure-edition \
  --all \
  -o table
```

Use the exact URN returned by Azure. The version observed during this
exercise was:

``` text
MicrosoftWindowsServer:WindowsServer:2025-datacenter-azure-edition:26100.33991.261210
```

Example deployment command:

``` bash
az vm create \
  --resource-group rg-globalretail-prod-001 \
  --name vm-win-db-01 \
  --location eastus \
  --image MicrosoftWindowsServer:WindowsServer:2025-datacenter-azure-edition:26100.33991.261210 \
  --size Standard_DS1_v2 \
  --admin-username azureuser \
  --public-ip-sku Standard
```

**Lesson learned:** Confirm Marketplace image URNs and versions rather
than guessing image aliases. Image versions can change, so query them
again when repeating the lab.

------------------------------------------------------------------------

### Challenge 3: Windows 11 deployment failed because of the DSv5 quota

**What happened**

The first Windows 11 deployment attempt omitted the VM size. Azure
selected a DSv5-family size and the deployment failed with the same
VM-family quota issue.

**Cause**

The deployment relied on Azure's default size selection, which selected
a family with no approved quota.

**Solution**

Specify a size explicitly. The revised command used `Standard_DS2_v2`:

``` bash
az vm create \
  --resource-group rg-globalretail-prod-001 \
  --name vm-win11-client-01 \
  --computer-name win11client01 \
  --location eastus \
  --image MicrosoftWindowsDesktop:windows-11:win11-24h2-pro:latest \
  --size Standard_DS2_v2 \
  --admin-username azureuser \
  --license-type Windows_Client \
  --security-type TrustedLaunch
```

Check the size and its restrictions before deployment:

``` bash
az vm list-skus \
  --location eastus \
  --resource-type virtualMachines \
  --query "[?name=='Standard_DS2_v2'].{Name:name,Restrictions:restrictions}" \
  -o json
```

**Lesson learned:** Explicitly select a VM size that is available to the
subscription and compatible with the required image and security
configuration.

------------------------------------------------------------------------

### Challenge 4: Windows computer name exceeded the 15-character limit

**What happened**

Azure rejected the Windows 11 deployment with an error similar to:

``` text
InvalidParameter
target: osProfile.computerName
Windows computer name cannot be more than 15 characters long.
```

**Cause**

The Azure VM resource name was automatically being used to derive the
Windows computer name. The resource name `vm-win11-client-01` exceeded
the Windows hostname limit.

**Solution**

Keep the Azure resource name, but provide a shorter Windows computer
name using `--computer-name`:

``` bash
--name vm-win11-client-01 \
--computer-name win11client01
```

The Windows computer name must be no longer than 15 characters and must
follow Windows naming rules.

**Lesson learned:** The Azure resource name and the operating-system
computer name are separate values. Set them independently when
necessary.

------------------------------------------------------------------------

### Challenge 5: Ubuntu VM deployment exceeded total regional vCPU quota

**What happened**

The Ubuntu VM deployment using `Standard_B2s` failed with:

``` text
QuotaExceeded
Current Limit: 10
Current Usage: 9
Additional Required: 2
Minimum New Limit Required: 11
```

**Cause**

The subscription had a total regional quota of 10 vCPUs in East US. Nine
were already in use, leaving only one available. `Standard_B2s` required
two vCPUs.

This is different from a VM-family quota. The deployment was blocked by
the overall regional core limit.

**Solution A: Use a one-vCPU VM size**

A smaller size such as `Standard_B1s` may fit within the remaining
quota, provided it is available and no other deployment consumes that
capacity:

``` bash
az vm create \
  --resource-group rg-globalretail-prod-001 \
  --name vm-linux-web-01 \
  --location eastus \
  --image Ubuntu2204 \
  --size Standard_B1s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard
```

**Solution B: Request a regional quota increase**

In Azure Portal:

1.  Open **Quotas**.
2.  Select **Microsoft.Compute**.
3.  Select **East US**.
4.  Find **Total Regional vCPUs**.
5.  Request an increase to at least 11; requesting 12 provides a little
    headroom.

**Lesson learned:** Check the total regional quota as well as the quota
for the selected VM family. A smaller VM can help when the subscription
has limited capacity.

------------------------------------------------------------------------

### Challenge 6: Azure CLI displayed a confusing Python traceback

**What happened**

After a failed deployment, Azure CLI displayed:

``` text
The content for this response was already consumed
```

It also showed a Python traceback.

**Cause**

The traceback occurred while Azure CLI was handling the original
deployment error. In this exercise, the underlying Azure response
contained the useful cause, such as `QuotaExceeded` or
`InvalidParameter`.

**Solution**

Read the inner Azure error details first. Look for fields such as:

-   `Code`
-   `Message`
-   `Exception Details`
-   `QuotaExceeded`
-   `InvalidParameter`
-   `ResourceNotFound`

Do not treat the final Python traceback as the root cause when Azure has
already returned a specific deployment error.

**Lesson learned:** Identify the first meaningful Azure deployment error
before troubleshooting the CLI traceback.

------------------------------------------------------------------------

### Challenge 7: Windows 11 Marketplace image showed a deprecation warning

**What happened**

The image `MicrosoftWindowsDesktop:windows-11:win11-24h2-pro:latest`
displayed a warning that it was scheduled to be deprecated or blocked
after January 20, 2027.

**Cause**

The selected Marketplace image has a lifecycle deadline.

**Solution**

Before future deployments, query the available Windows 11 image offers
and SKUs, then select a supported image version:

``` bash
az vm image list-offers \
  --location eastus \
  --publisher MicrosoftWindowsDesktop \
  -o table
```

``` bash
az vm image list-skus \
  --location eastus \
  --publisher MicrosoftWindowsDesktop \
  --offer windows-11 \
  -o table
```

Check the image's current lifecycle and compatibility before using it.

**Lesson learned:** Avoid building long-lived automation around an image
that is approaching deprecation.

------------------------------------------------------------------------

### Challenge 8: Resource group cleanup

**What happened**

After experimenting with VM deployments, a command was needed to remove
the lab resource group and its resources.

**Solution**

Delete the resource group:

``` bash
az group delete \
  --name rg-globalretail-prod-001 \
  --yes \
  --no-wait
```

Check whether it still exists:

``` bash
az group exists \
  --name rg-globalretail-prod-001
```

A result of `false` means the resource group no longer exists.

**Important:** Deleting a resource group deletes all resources contained
in it, including VMs, disks, network interfaces, virtual networks, and
public IP addresses. Confirm that you do not need any of those resources
before running the command.

**Lesson learned:** Clean up lab resources deliberately to avoid
unnecessary charges, but verify that the resource group contains only
resources intended for deletion.

------------------------------------------------------------------------

## 3. Useful pre-deployment checks

Run these commands before creating VMs.

### Confirm the active subscription

``` bash
az account show \
  --query "{Name:name, Subscription:id, State:state}" \
  -o table
```

### Confirm the resource group exists

``` bash
az group exists \
  --name rg-globalretail-prod-001
```

### Check regional usage and quota

``` bash
az vm list-usage \
  --location eastus \
  -o table
```

### Check available VM sizes

``` bash
az vm list-sizes \
  --location eastus \
  -o table
```

### Check a specific VM size and restrictions

``` bash
az vm list-skus \
  --location eastus \
  --resource-type virtualMachines \
  --query "[?name=='Standard_B1s'].{Name:name,Restrictions:restrictions}" \
  -o json
```

### Check deployed VMs

``` bash
az vm list \
  --resource-group rg-globalretail-prod-001 \
  --show-details \
  -o table
```

------------------------------------------------------------------------

## 4. Key lessons learned

1.  **Quota is a deployment requirement:** Check total regional vCPU
    quota and VM-family quota before selecting a VM size.
2.  **Specify VM sizes explicitly:** Do not rely on Azure's default size
    selection.
3.  **Use valid Marketplace image references:** Query the publisher,
    offer, SKU, and version.
4.  **Respect operating-system naming rules:** Windows computer names
    cannot exceed 15 characters.
5.  **Understand Azure security settings:** Windows 11 deployments may
    require compatible Trusted Launch settings.
6.  **Separate root errors from CLI tracebacks:** The inner Azure error
    usually identifies the actual failure.
7.  **Watch image lifecycle warnings:** Use supported images for new
    deployments.
8.  **Manage resources and costs:** Delete unused lab resources only
    after checking what the resource group contains.

------------------------------------------------------------------------

## 5. Final deployment status checklist

Update this checklist after verifying the resources in Azure.

-   [ ] Windows Server VM (`vm-win-db-01`) successfully deployed.
-   [ ] Windows 11 client VM (`vm-win11-client-01`) successfully
    deployed.
-   [ ] Windows 11 availability-zone VMs successfully deployed, if
    required.
-   [ ] Ubuntu web VM (`vm-linux-web-01`) successfully deployed.
-   [ ] SSH access to the Ubuntu VM tested.
-   [ ] Windows access tested.
-   [ ] VM sizes and regional quota verified.
-   [ ] Unused resources removed.

## 6. Conclusion

This lab highlighted practical challenges involved in deploying Azure
virtual machines through Azure CLI, particularly subscription quotas,
Marketplace image identification, Windows naming requirements, security
configuration, and resource cleanup.

The main takeaway is to validate the subscription, region, image, VM
size, and quota before starting a deployment. Doing these checks first
makes deployments more predictable and reduces repeated failures.
