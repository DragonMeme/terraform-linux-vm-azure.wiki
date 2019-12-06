# Welcome to the terraform-linux-vm-azure wiki!

Here is a comprehensive guide on how to use terraform and also how the code in this repository works.
Note that deploying a virtual machine costs money.

## Contents:
In order to run a virtual machine, these components are needed:
* Virtual network: Network that connects VM to VM(s) or other components.
* Subnet: Handles IP address(es) processes.
* Public IP Address: The address needed to connect to VM.
* Network Security Group: Decides how the VM should be accessed, in this case we use SSH and RDP to access the VM.
* Network Interface: Helps connect the host to the private/public network.

But in this case, route table is optional as not a lot of people would be accessing the VM.

The components above are already set in `main.tf` along with the implementation of the virtual machine.

`outputs.tf` contains the output of the command needed to access the virtual machine along with the password to log in to the virtual machine in case the password is forgotten.

`variables.tf` contains default values for most inputs if not assigned any value in a `.auto.tfvars` file.

`share-state.tf` contains the backend and can be removed if needed.

## Requirements
* Azure CLI
* Microsoft Azure Account with the following:
    * Subscription ID
    * Tenant ID
* [Terraform](https://www.terraform.io/downloads.html)
* git