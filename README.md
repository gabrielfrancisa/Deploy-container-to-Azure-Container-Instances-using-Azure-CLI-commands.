# Deploy-container-to-Azure-Container-Instances-using-Azure-CLI-commands.
This project, I deploy and run a container in Azure Container Instances (ACI) using Azure CLI. we will learn how to create a container group, specify container settings, and verify that your containerised application is running in the cloud through a port.


Tasks performed in this exercise:
1. Create Azure Container Instance resources in Azure
2. Create and deploy a container
3. Verify the container is running


>>> Create a resource group
In your browser, navigate to the Azure portal https://portal.azure.com, signing in with your Azure credentials if prompted.

Use the [>_] button to the right of the search bar at the top of the page to create a new Cloud Shell in the Azure portal, selecting a Bash environment. The cloud shell provides a command-line interface in a pane at the bottom of the Azure portal. If you are prompted to select a storage account to persist your files, select No storage account required, your subscription, and then select Apply.

Note: If you have previously created a cloud shell that uses a PowerShell environment, switch it to Bash.

>>> Create a resource group for the resources needed for this exercise.
Replace myResourceGroup with a name you want to use for the resource group.
You can replace eastus with a region near you if needed. If you already have a resource group you want to use, proceed to the next step.

Resource Group has already been created (myResourceGrouplod54826612) and you may safely skip this step.

#BASH 1
>>> az group create --location eastus --name myResourceGroup

Create and deploy a container
You create a container by providing a name, a Docker image, and an Azure resource group to the az container create command. You expose the container to the Internet by specifying a DNS name label.

Run the following command to create a DNS name used to expose your container to the Internet. Your DNS name must be unique, run this command from Cloud Shell to create a variable that holds a unique name.

#BASH 2
>>> DNS_NAME_LABEL=aci-example-54826612

Run the following command to create a container instance. 
Replace myLocation with an Azure region near you.

#BASH 3
>>> az container create --resource-group myResourceGrouplod54826612 \
    > --name mycontainer \
    > --image mcr.microsoft.com/azuredocs/aci-helloworld \
    > --ports 80 \
    > --dns-name-label $DNS_NAME_LABEL --location myLocation \
    > --os-type Linux \
    > --cpu 1 \
    > --memory 1.5 

In the previous command, $DNS_NAME_LABEL specifies your DNS name.
The image name, mcr.microsoft.com/azuredocs/aci-helloworld, refers to a Docker image that runs a basic Node.js web application.


>>> Move to the next section after the az container create command is finished.
1. Verify the container is running
2. You can check the containers build status with the az container show command.

Run the following command to check the provisioning status of the container you created. Replace myResourceGroup with the value you used earlier.

#BASH 4
>>> az container show --resource-group myResourceGrouplod54826612 \
    > --name mycontainer \
    > --query "{FQDN:ipAddress.fqdn,ProvisioningState:provisioningState}" \
    > --out table 
You see your container's fully qualified domain name (FQDN) and its provisioning state. Here's an example.

```output sample
FQDN                                    ProvisioningState
--------------------------------------  -------------------
aci-wt.eastus.azurecontainer.io         Succeeded
Note: If your container is in the Creating state, wait a few moments and run the command again until you see the Succeeded state.
```
From a browser, navigate to your container's FQDN to see it running. You may get a warning that the site isn't safe.


Always clean up resources
Now that you have finished the exercise, you should delete the cloud resources you created to avoid unnecessary resource usage.

In your browser, navigate to the Azure portal https://portal.azure.com, signing in with your Azure credentials if prompted.
Navigate to the resource group you created and view the contents of the resources used in this exercise.
On the toolbar, select Delete resource group.
Enter the resource group name and confirm that you want to delete it.

NOTE: Deleting a resource group deletes all resources contained within it. If you chose an existing resource group for this exercise, any existing resources outside the scope of this exercise will also be deleted.

Congratulations
project is Complete.

