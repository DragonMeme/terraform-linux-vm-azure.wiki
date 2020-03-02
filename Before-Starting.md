## Requirements
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)
* [Microsoft Azure Account](https://azure.microsoft.com/en-us/services/devops/) with the following:
    * Subscription ID
    * Tenant ID
* [Terraform](https://www.terraform.io/downloads.html)
* [git](https://git-scm.com/)

## Start

Clone this repository using the command (for local-state)
```
git clone -b local-state https://github.com/DragonMeme/terraform-linux-vm-azure.git
```
or (for remote-state)
```
git clone -b remote-state https://github.com/DragonMeme/terraform-linux-vm-azure.git
```

Login to azure using `az login`.

You will have a list consisting of your subscription ID (key is `id`) and tenant ID (key is `tenantId`).

Now create a `.auto.tfvars` file and put in the necessary values for the variables:

Example: 

`example.auto.tfvars` file contents (replace with your own valid ids):
```tfvars
  subscription_id = "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
  tenant_id = "OOOOOOOO-OOOO-OOOO-OOOO-OOOOOOOOOOOO"

  # Optional
  tags = {
    createdBy = "Jason"
    environment = "VM"
    project = "Linux"
  }
  hostName = "myVM"
  # If adding username, username can only contain letters.
  adminUser = "ubuntu"
  # If changing username, must add password that contains uppercase 
  # and lowercase letters and numbers and 6-72 characters long.
  adminPassword = "Port4b1e"
  # Recommended if the domain name is taken.
  nameDNS = "linuxisawesome2019"
```

There are two states that you can choose to follow after creating your `.auto.tfvas` file.
Local State and Remote State.

Local State: Just delete the `share-state.tf` file and then proceed.

Remote State: You will have to create a resource group with the same name and region as the backend and then proceed.
