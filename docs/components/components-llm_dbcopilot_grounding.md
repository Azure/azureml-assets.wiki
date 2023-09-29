# LLM - DBCopilot Grounding DB

# llm_dbcopilot_grounding

## Overview 

**Description**:

**Version**: 0.0.28

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_dbcopilot_grounding/version/0.0.28](https://ml.azure.com/registries/azureml/components/llm_dbcopilot_grounding/version/0.0.28)

## Inputs 

| Name              | Description | Type    | Default | Optional | Enum |
| ----------------- | ----------- | ------- | ------- | -------- | ---- |
| asset_uri         |             | string  |         | True     |      |
| max_tables        |             | integer |         | True     |      |
| max_columns       |             | integer |         | True     |      |
| max_rows          |             | integer |         | True     |      |
| max_sampling_rows |             | integer |         | True     |      |
| max_text_length   |             | integer |         | True     |      |
| selected_tables   |             | string  |         | True     |      |
| column_settings   |             | string  |         | True     |      |

## Outputs 

| Name                          | Description | Type       |
| ----------------------------- | ----------- | ---------- |
| output_chunk_file             |             | uri_folder |
| output_grounding_context_file |             | uri_folder |

### Environment

azureml:llm-dbcopilot-embeddings@latest