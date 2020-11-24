In this section we discuss building a resource group on the Azure Cloud Platform through the [Azure Portal](https://portal.azure.com/). It is assumed user has an [Microsoft Azure](https://azure.microsoft.com/en-us/free) and logged in.

Step 1. [Create or use existing resource group ](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal). Using a resource group will allow the user to maintain a separate group of resources that may include, VMs and storage blob, that will be required for this project.

Step 2. [Create a Linux Virtual Machine (VM)](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal). We use a Linux VM for this project, specifically the [Ubuntu Linux VM 18.04-LTS](https://azure.microsoft.com/en-us/resources/templates/101-vm-simple-linux/), as this particular kernel of Linux is the commonly used and easy to use.  

![Example image](https://github.com/tonychang-cspinc/AIforEarth-Forest-Disturbance/blob/master/images/VM_creation.png)

Selection of the VM size is mainly up to the user, however CSP suggests for this project to use the [Standard_D2s_v3 - 2 vcpus, 8 GiB memory](https://docs.microsoft.com/en-us/azure/virtual-machines/dv2-dsv2-series). 