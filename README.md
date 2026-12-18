# Azure Infrastructure Fundamentals

Provisioned a resource group, Linux/Windows/Windows 11 VMs, an availability zone HA setup, and Nginx/IIS web server roles on Azure.

## Commands Covered

```bash
az group create --name rg-globalretail-prod-001 --location eastus
az vm create --resource-group rg-globalretail-prod-001 --name vm-linux-web-01 --image Ubuntu2204 --generate-ssh-keys
az vm create --resource-group rg-globalretail-prod-001 --name vm-win-db-01 --image Win2022Datacenter --admin-username azureuser --admin-password P@ssw0rd1234!
az vm create --resource-group rg-globalretail-prod-001 --name vm-win11-ha-cluster --zone 1
az vm run-command invoke --resource-group rg-globalretail-prod-001 --name vm-linux-web-01 --command-id RunShellScript --scripts sudo