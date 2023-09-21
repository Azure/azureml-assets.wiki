# Batch Output Formatter

# batch_output_formatter

## Overview 

**Description**: Output Formatter for batch inference output

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/batch_output_formatter/version/0.0.1](https://ml.azure.com/registries/azureml/components/batch_output_formatter/version/0.0.1)

## Inputs 

| Name                   | Description                                                                                                                                                                                       | Type       | Default | Optional | Enum |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------- | -------- | ---- |
| batch_inference_output | The raw batch inference output.                                                                                                                                                                   | uri_folder |         | False    |      |
| metadata_key           | The metadata key that stores ground truth `label_key` in the response. If using azureml llama model and pass `_batch_request_metadata`, then this one can left empty or using `request_metadata`. | string     |         | True     |      |
| label_key              | The key that stores the ground truth value.                                                                                                                                                       | string     |         | False    |      |

## Outputs 

| Name              | Description | Type     |
| ----------------- | ----------- | -------- |
| prediction_data   |             | uri_file |
| perf_data         |             | uri_file |
| ground_truth_data |             | uri_file |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest