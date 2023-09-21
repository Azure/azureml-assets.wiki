# Prepare Batch Inference

# batch_endpoint_preparer

## Overview 

**Description**: Prepare the jsonl file and endpoint for batch inference component.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/batch_endpoint_preparer/version/0.0.1](https://ml.azure.com/registries/azureml/components/batch_endpoint_preparer/version/0.0.1)

## Inputs 

| Name                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Type       | Default | Optional | Enum |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | ------- | -------- | ---- |
| input_dataset       | Input jsonl dataset that contains prompt.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | uri_folder |         | False    |      |
| batch_input_pattern | The string for the batch input pattern. The input should be the payload format with substitution for the key for the value put in the `###<key>`. For example, one can use the following format for a llama text-gen model with a input dataset has `prompt` for the payload and `_batch_request_metadata` storing the corresponding ground truth. {"input_data": { "input_string": ["###<prompt>"], "parameters": { "temperature": 0.6, "max_new_tokens": 100, "do_sample": true } }, "_batch_request_metadata": ###<_batch_request_metadata> } | string     |         | False    |      |

## Outputs 

| Name           | Description                                          | Type    |
| -------------- | ---------------------------------------------------- | ------- |
| formatted_data | Path to the folder where the payload will be stored. | mltable |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest