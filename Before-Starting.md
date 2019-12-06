Clone this repository using the command:
```
git clone -b local-state https://github.com/DragonMeme/terraform-linux-vm-azure.git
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
  # If changing username, must add password that contains uppercase and lowercase letters and numbers and 6-72 characters long.
  adminPassword = "Port4b1e"
  # Recommended if the domain name is taken.
  nameDNS = "linuxisawesome2019"
```

Note that if you are using remote state, you will have to have the backend be named according to the name of the storage group for that particular resource group.
