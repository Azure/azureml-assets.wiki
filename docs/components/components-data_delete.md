# Data Delete

# data_delete

## Overview 

Delete data file from Azure OpenAI resource

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/data_delete/version/0.0.1](https://ml.azure.com/registries/azureml/components/data_delete/version/0.0.1)

## Inputs 

| Name                    | Description                                                    | Type     | Default | Optional | Enum |
| ----------------------- | -------------------------------------------------------------- | -------- | ------- | -------- | ---- |
| endpoint_name           | The endpoint name or AOAI resource name.                       | string   |         | False    |      |
| endpoint_resource_group | Resource group for the AOAI resource.                          | string   |         | True     |      |
| endpoint_subscription   | Subscription for the AOAI resource.                            | string   |         | True     |      |
| data_upload_output      | Contains data upload output file in JSON/custom class format   | uri_file |         | False    |      |
| wait_for_finetuning     | Contains finetune step output file in JSON/custom class format | uri_file |         | True     |      |

### Environment

azureml://registries/azureml-staging/environments/aoai-data-upload-finetune/versions/1