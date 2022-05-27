# Overview
This tutorial wiki is intending to get you started with org registry. By end of the tutorial, you should have:
* A registry created in your own subscription
* Some assets (components and environments) created in the registry
* A successful job run with the assets

# Step 1 - Create Registry using bicep file
Pre-req:
* Please send your subscription to [Registry Channel](https://teams.microsoft.com/l/channel/19%3a0a6f47f273f84290bb4e651582345a24%40thread.tacv2/Registries%2520(was%2520Feeds)?groupId=9afd1b1e-79ba-4975-9d50-912f53962917&tenantId=72f988bf-86f1-41af-91ab-2d7cd011db47) to get whitelisted first. And tag Fahd Kamal

After it's whitelisted, then
* Download this folder: https://msdata.visualstudio.com/Vienna/_git/vienna?path=/src/azureml-api/tools/CreateAzureMLRegistry/V1&version=GC528f7371739da8045678bbfd3e52cd2e1d04194a
* Modify the contoso.sh script to point to your own subscription and resource group.
* Modify contosoml.json to your own registry name
* Run the shell script
After it's successful, you will get a working registry now

# Step 2 - Create Assets
## Install CLI
```
az extension remove -n azure-cli-ml
az extension remove -n ml
az extension add --source https://azuremlsdktestpypi.blob.core.windows.net/wheels/azureml-v2-cli-e2e-test/63720761/ml-0.0.63720761-py3-none-any.whl --pip-extra-index-urls https://azuremlsdktestpypi.azureedge.net/azureml-v2-cli-e2e-test/63720761 --yes

// activate the private feature enable it through environment variable:
// <for Powershell>
$Env:AZURE_ML_CLI_PRIVATE_FEATURES_ENABLED=$true 
// <for bash>
export AZURE_ML_CLI_PRIVATE_FEATURES_ENABLED=true
```

## Create component 
If you don't have any component spec, you could use this one. Save this as spec.yaml
```
$schema: https://azuremlschemas.azureedge.net/latest/commandComponent.schema.json
type: command

description: >-
  Simple Hello World LS command

name: helloregistry
display_name: 
version: 1

environment: azureml://registries/CuratedRegistry/environments/AzureML-minimal-ubuntu18.04-py37-cpu-inference/versions/34

command: ls
```
Then run this to create a component
```
az ml component create --file spec.yaml --registry-name YOUR-REGISTRY-NAME --workspace YOUR-WORKSPACE-IN-THE-SAME-REGION --resource-group WORKSPACE-RESOURCE-GROUP
```
Notice that you still need to point to a workspace right now, but it won't be needed in the future. 

If the creation is successful, you could see the component here:
* https://ml.azure.com/registries/YOUR-REGISTRY-NAME/components?flight=GlobalRegistries
* In Pipeline Designer UI, by adding this flight: flight=nml,registryAsset. Such as 
`https://ml.azure.com/experiments?wsid=/subscriptions/59032f82-256a-462d-a725-92fcf3858502/resourceGroups/registries/providers/Microsoft.MachineLearningServices/workspaces/wayliu-workspace&flight=nml,registryAsset,GlobalRegistries&tid=b44d07d7-b9ef-4005-ae99-281a18257d93`

# Step 3 - Submit a test job
You could either do it via pipeline designer UI. Or if you prefer CLI:

Save this to job.yaml
```
$schema: https://azuremlschemas.azureedge.net/latest/pipelineJob.schema.json
type: pipeline

# <jobs>
settings:
  default_datastore: azureml:workspaceblobstore
  continue_on_step_failure: true

jobs:
  generate:
    type: command
    component: azureml://registries/YOUR-REGISTRY-NAME/components/helloregistry/versions/1
    compute: azureml:cpu-cluster
```
Then do 
```
az ml job create --file .\job.yaml --resource-group xxx --workspace-name xxx --subscription xxx
```