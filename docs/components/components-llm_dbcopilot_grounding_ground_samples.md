# DBCopilot Grounding Ground Samples Component

# llm_dbcopilot_grounding_ground_samples

## Overview 

**Description**:

**Version**: 0.0.4

### Tags 



**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_dbcopilot_grounding_ground_samples/version/0.0.4](https://ml.azure.com/registries/azureml/components/llm_dbcopilot_grounding_ground_samples/version/0.0.4)

## Inputs 

| Name              | Description | Type       | Default | Optional | Enum |
| ----------------- | ----------- | ---------- | ------- | -------- | ---- |
| grounding_context |             | uri_folder |         | False    |      |
| include_builtin   |             | boolean    |         | True     |      |
| tools             |             | string     |         | True     |      |
| sample_folder     |             | uri_folder |         | True     |      |

## Outputs 

| Name              | Description | Type       |
| ----------------- | ----------- | ---------- |
| output_chunk_file |             | uri_folder |

### Environment

azureml:llm-dbcopilot-embeddings@latest