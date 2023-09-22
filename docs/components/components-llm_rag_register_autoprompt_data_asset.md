# LLM - Register AutoPrompt Data Asset

# llm_rag_register_autoprompt_data_asset

## Overview 

**Description**: Registers a QA data csv or json and supporting files as an AzureML data asset

**Version**: 0.0.18

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_rag_register_autoprompt_data_asset/version/0.0.18](https://ml.azure.com/registries/azureml/components/llm_rag_register_autoprompt_data_asset/version/0.0.18)

## Inputs 

| Name            | Description                                                                       | Type     | Default | Optional | Enum              |
| --------------- | --------------------------------------------------------------------------------- | -------- | ------- | -------- | ----------------- |
| storage_uri     | Folder containing MLIndex to be registered.                                       | uri_file |         |          |                   |
| asset_name      | Name of the QA data registered dataset                                            | string   |         | True     |                   |
| register_output | Boolean to determine whether generated data should be saved as an AzureML Dataset | string   | False   |          | ['True', 'False'] |

### Environment

azureml:llm-rag-embeddings@latest