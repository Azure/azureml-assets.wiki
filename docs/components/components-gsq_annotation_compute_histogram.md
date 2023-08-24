# Annotation - Compute Histogram

# gsq_annotation_compute_histogram

## Overview 

**Description**: Compute annotation histogram given a deployment's model data input.

**Version**: 0.3.4

**View in Studio**: [https://ml.azure.com/registries/azureml/components/gsq_annotation_compute_histogram/version/0.3.4](https://ml.azure.com/registries/azureml/components/gsq_annotation_compute_histogram/version/0.3.4)

## Inputs 

| Name                          | Description                                                               | Type    | Default      | Optional | Enum |
| ----------------------------- | ------------------------------------------------------------------------- | ------- | ------------ | -------- | ---- |
| production_dataset            |                                                                           | mltable |              |          |      |
| metric_names                  | a comma-separated list of metric names to compute                         | string  | groundedness |          |      |
| model_deployment_name         | model name, e.g., name of the deployment for Azure OpenAI                 | string  |              | False    |      |
| workspace_connection_arm_id   | path to the workspace connection                                          | string  |              | False    |      |
| groundedness_rating_threshold |                                                                           | integer | 3            | True     |      |
| similarity_rating_threshold   |                                                                           | integer | 3            | True     |      |
| relevance_rating_threshold    |                                                                           | integer | 3            | True     |      |
| fluency_rating_threshold      |                                                                           | integer | 3            | True     |      |
| coherence_rating_threshold    |                                                                           | integer | 3            | True     |      |
| sample_rate                   | sample rate for the input dataset, should be greater than 0 and at most 1 | number  |              | True     |      |

## Outputs 

| Name      | Description | Type    |
| --------- | ----------- | ------- |
| histogram |             | mltable |