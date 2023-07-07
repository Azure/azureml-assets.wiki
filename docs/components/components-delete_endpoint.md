# Delete Endpoint

# delete_endpoint

## Overview 

**Description**: Deletes an endpoint resource.

**Version**: 0.0.3

### Tags 

`Preview`  `Internal` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/delete_endpoint/version/0.0.3](https://ml.azure.com/registries/azureml/components/delete_endpoint/version/0.0.3)

## Inputs 

Output of registering component

| Name                     | Description                                     | Type     | Default | Optional | Enum |
| ------------------------ | ----------------------------------------------- | -------- | ------- | -------- | ---- |
| model_deployment_details | JSON file that contains the deployment details. | uri_file |         | True     |      |
| endpoint_name            | Name of the endpoint to delete.                 | string   |         | True     |      |
| deployment_name          | Name of the deployment to delete.               | string   |         | True     |      |

### Environment

azureml://registries/azureml/environments/python-sdk-v2/versions/6