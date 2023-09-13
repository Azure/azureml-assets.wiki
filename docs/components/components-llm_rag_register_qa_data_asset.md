# LLM - Register QA Generation Data Asset

# llm_rag_register_qa_data_asset

## Overview 

**Description**: Registers a QA data csv or json and supporting files as an AzureML data asset

**Version**: 0.0.13

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_rag_register_qa_data_asset/version/0.0.13](https://ml.azure.com/registries/azureml/components/llm_rag_register_qa_data_asset/version/0.0.13)

## Inputs 

| Name            | Description                                                                       | Type       | Default | Optional | Enum              |
| --------------- | --------------------------------------------------------------------------------- | ---------- | ------- | -------- | ----------------- |
| storage_uri     | Folder containing MLIndex to be registered.                                       | uri_folder |         |          |                   |
| asset_name      | Name of the QA data registered dataset                                            | string     |         | True     |                   |
| output_format   | File type to save the dataset as. Options are 'csv' and 'json'                    | string     | json    |          |                   |
| register_output | Boolean to determine whether generated data should be saved as an AzureML Dataset | string     | False   |          | ['True', 'False'] |

### Environment

azureml:llm-rag-embeddings@latest