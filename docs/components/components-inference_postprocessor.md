# Inference Postprocessor

# inference_postprocessor

## Overview 

**Description**: Inference Postprocessor

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/inference_postprocessor/version/0.0.1](https://ml.azure.com/registries/azureml/components/inference_postprocessor/version/0.0.1)

## Inputs 

| Name                             | Description                                                                                                                                                                                                                                                                                                      | Type     | Default | Optional | Enum |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------- | -------- | ---- |
| prediction_dataset               | A file that contains predicted values                                                                                                                                                                                                                                                                            | uri_file |         | False    |      |
| prediction_column_name           | Key in prediction dataset that contains predictions.                                                                                                                                                                                                                                                             | string   |         | False    |      |
| ground_truth_dataset             | A file that contains the ground truth                                                                                                                                                                                                                                                                            | uri_file |         | True     |      |
| ground_truth_column_name         | Key in ground truth dataset that contains ground truth. If ground_truth_dataset is given, then, this is required input.                                                                                                                                                                                          | string   |         | True     |      |
| prediction_probabilities_dataset | A file that contains the prediction probabilities.                                                                                                                                                                                                                                                               | uri_file |         | True     |      |
| separator                        | The separator used in few_shot patterns. One common example is "###". If provided, response will be split on this separator, and only the first part will be used. Example: "This is the first part ### This is the second part" will result in "This is the first part".                                        | string   |         | True     |      |
| regex_expr                       | A regular expression to extract the answer from the inference results. The pattern must contain a group to be extracted. The first group and the first match will be used. Example: "\n\nThe answer is: (\d)."                                                                                                   | string   |         | True     |      |
| extract_value_at_index           | If the regex_expr finds multiple strings matching the pattern in `regex_expr`, this can be used to extract the preferred value at a given index out of all matched patterns to be used as prediction value. If omitted, the default behaviour is first matched.                                                  | integer  |         | True     |      |
| strip_prefix                     | Characters to remove from the beginning of the extracted answer. It is applied in the very end of the extraction process.                                                                                                                                                                                        | string   |         | True     |      |
| strip_suffix                     | Characters to remove from the end of the extracted answer. It is applied in the very end of the extraction process.                                                                                                                                                                                              | string   |         | True     |      |
| template                         | Jinja template containing logic to extract prediction.                                                                                                                                                                                                                                                           | string   |         | True     |      |
| script_path                      | Path to the custom postprocessor python script to extract prediction. This [base template] (https://github.com/Azure/azureml-assets/tree/main/assets/aml-benchmark/scripts/custom_inference_postprocessors/base_postprocessor_template.py) tshould be used to create a custom postprocessor script.              | uri_file |         | True     |      |
| encoder_config                   | JSON serialized dictionary to perform mapping. Must contain key-value pair "column_name": "<actual_column_name>" whose value needs mapping, followed by key-value pairs containing idtolabel or labeltoid mappers. Example format: {"column_name":"label", "0":"NEUTRAL", "1":"ENTAILMENT", "2":"CONTRADICTION"} | string   |         | True     |      |

## Outputs 

| Name                  | Description                                                  | Type     |
| --------------------- | ------------------------------------------------------------ | -------- |
| output_dataset_result | Path to the output the post processed result in .jsonl file. | uri_file |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest