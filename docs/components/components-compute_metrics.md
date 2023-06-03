# Compute Metrics

# compute_metrics

## Overview 

**Description**: Calculate model performance metics, given ground truth and prediction data.

**Version**: 0.0.9

### Tags 

`type : evaluation`  `sub_type : compute_metrics`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/compute_metrics/version/0.0.9](https://ml.azure.com/registries/azureml/components/compute_metrics/version/0.0.9)

## Inputs 

| Name                             | Description                                                                                                            | Type     | Default                | Optional | Enum                                                                                                                                                                                                                                                                                                                                                              |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | -------- | ---------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| task                             | Task type                                                                                                              | string   | tabular-classification |          | ['tabular-classification', 'tabular-classification-multilabel', 'tabular-regression', 'tabular-forecasting', 'text-classification', 'text-classification-multilabel', 'text-named-entity-recognition', 'text-summarization', 'question-answering', 'text-translation', 'text-generation', 'fill-mask', 'image-classification', 'image-classification-multilabel'] |
| ground_truth                     | Ground Truths of Test Data as a 1-column JSON Lines file                                                               | uri_file |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| ground_truth_mltable             | Ground Truth of Test Data as MLTable folder                                                                            | mltable  |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| ground_truth_column_name         | Column name which contains ground truths in provided uri file for ground_truth. (Optional if we have one column name.) | string   |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| prediction                       | Model Predictions as a 1-column JSON Lines file                                                                        | uri_file |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| prediction_mltable               | Model Predictions as MLTable folder                                                                                    | mltable  |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| prediction_column_name           | Column name which contains ground truths in provided uri file for prediction. (Optional if we have one column name.)   | string   |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| prediction_probabilities         | Predictions Probabilities as 1-column JSON Lines file                                                                  | uri_file |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| prediction_probabilities_mltable | Predictions Probabilities as MLTable folder                                                                            | mltable  |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| evaluation_config                | Additional parameters required for evaluation.                                                                         | uri_file |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |
| evaluation_config_params         | JSON Serielized string of evaluation_config                                                                            | string   |                        | True     |                                                                                                                                                                                                                                                                                                                                                                   |

## Outputs 

| Name              | Description | Type       |
| ----------------- | ----------- | ---------- |
| evaluation_result |             | uri_folder |

### Environment

azureml://registries/azureml/environments/model-evaluation/versions/7