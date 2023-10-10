# Batch Output Formatter

# batch_output_formatter

## Overview 

**Description**: Output Formatter for batch inference output

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/batch_output_formatter/version/0.0.1](https://ml.azure.com/registries/azureml/components/batch_output_formatter/version/0.0.1)

## Inputs 

| Name                    | Description                                                                                                                                                                                       | Type       | Default      | Optional | Enum                        |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------ | -------- | --------------------------- |
| batch_inference_output  | The raw batch inference output.                                                                                                                                                                   | uri_folder |              | False    |                             |
| metadata_key            | The metadata key that stores ground truth `label_key` in the response. If using azureml llama model and pass `_batch_request_metadata`, then this one can left empty or using `request_metadata`. | string     |              | True     |                             |
| label_key               | The key that stores the ground truth value.                                                                                                                                                       | string     |              | False    |                             |
| data_id_key             |                                                                                                                                                                                                   | string     |              | True     |                             |
| endpoint_url            |                                                                                                                                                                                                   | string     |              | False    |                             |
| ground_truth_input      | The raw batch inference output.                                                                                                                                                                   | uri_folder |              | True     |                             |
| handle_response_failure | The way that the formatter handles the failed response.                                                                                                                                           | string     | use_fallback | False    | ['use_fallback', 'neglect'] |
| fallback_value          | The fallback value that can be used when request payload failed.                                                                                                                                  | string     |              | True     |                             |
| is_performance_test     | If true, the performance test will be run.                                                                                                                                                        | boolean    | False        | False    |                             |

## Outputs 

| Name                 | Description | Type     |
| -------------------- | ----------- | -------- |
| predictions          |             | uri_file |
| performance_metadata |             | uri_file |
| ground_truth         |             | uri_file |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest