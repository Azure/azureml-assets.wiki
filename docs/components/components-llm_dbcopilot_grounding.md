# llm_dbcopilot_grounding

## Overview 



**Version**: 0.0.61

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_dbcopilot_grounding/version/0.0.61](https://ml.azure.com/registries/azureml/components/llm_dbcopilot_grounding/version/0.0.61)

## Inputs 

| Name                 | Description | Type    | Default | Optional | Enum |
| -------------------- | ----------- | ------- | ------- | -------- | ---- |
| asset_uri            |             | string  |         | True     |      |
| max_tables           |             | integer |         | True     |      |
| max_columns          |             | integer |         | True     |      |
| max_rows             |             | integer |         | True     |      |
| max_sampling_rows    |             | integer |         | True     |      |
| max_text_length      |             | integer |         | True     |      |
| max_knowledge_pieces |             | integer |         | True     |      |
| selected_tables      |             | string  |         | True     |      |
| column_settings      |             | string  |         | True     |      |
| include_views        |             | boolean |         | True     |      |

## Outputs 

| Name                          | Description | Type       |
| ----------------------------- | ----------- | ---------- |
| output_chunk_file             |             | uri_folder |
| output_grounding_context_file |             | uri_folder |

### Environment

azureml:llm-dbcopilot-embeddings@latest