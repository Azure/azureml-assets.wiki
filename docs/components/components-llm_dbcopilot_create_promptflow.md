# LLM - Create DBCopilot Prompt Flow

# llm_dbcopilot_create_promptflow

## Overview 



**Version**: 0.0.57

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_dbcopilot_create_promptflow/version/0.0.57](https://ml.azure.com/registries/azureml/components/llm_dbcopilot_create_promptflow/version/0.0.57)

## Inputs 

| Name                           | Description | Type       | Default | Optional | Enum |
| ------------------------------ | ----------- | ---------- | ------- | -------- | ---- |
| index_name                     |             | string     |         | False    |      |
| grounding_embedding_uri        |             | uri_folder |         | False    |      |
| embedding_aoai_deployment_name |             | string     |         | False    |      |
| db_context_uri                 |             | uri_folder |         | False    |      |
| asset_uri                      |             | string     |         | False    |      |
| chat_aoai_deployment_name      |             | string     |         | True     |      |
| example_embedding_uri          |             | uri_folder |         | True     |      |
| llm_config                     |             | string     |         | True     |      |
| runtime                        |             | string     |         | False    |      |
| knowledge_pieces               |             | string     |         | True     |      |
| include_views                  |             | boolean    |         | True     |      |
| instruct_template              |             | string     |         | True     |      |

## Outputs 

| Name | Description | Type |
| ---- | ----------- | ---- |

### Environment

azureml:llm-dbcopilot-embeddings@latest