# LLM - Register Vector Index Asset

# llm_rag_register_mlindex_asset

## Overview 

**Description**: Registers a MLIndex yaml and supporting files as an AzureML data asset

**Version**: 0.0.24

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_rag_register_mlindex_asset/version/0.0.24](https://ml.azure.com/registries/azureml/components/llm_rag_register_mlindex_asset/version/0.0.24)

## Inputs 

| Name        | Description                                 | Type       | Default | Optional | Enum |
| ----------- | ------------------------------------------- | ---------- | ------- | -------- | ---- |
| storage_uri | Folder containing MLIndex to be registered. | uri_folder |         |          |      |
| asset_name  | Name of the MLIndex registered dataset      | string     |         | True     |      |

## Outputs 

| Name     | Description                              | Type     |
| -------- | ---------------------------------------- | -------- |
| asset_id | Asset ID of the newly created data asset | uri_file |

### Environment

azureml:llm-rag-embeddings@latest