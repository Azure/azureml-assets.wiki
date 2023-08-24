# Generation Safety & Quality - Signal Monitor

# generation_safety_quality_signal_monitor

## Overview 

**Description**: Computes the content generation safety metrics over LLM outputs.

**Version**: 0.3.7

**View in Studio**: [https://ml.azure.com/registries/azureml/components/generation_safety_quality_signal_monitor/version/0.3.7](https://ml.azure.com/registries/azureml/components/generation_safety_quality_signal_monitor/version/0.3.7)

## Inputs 

| Name                            | Description                                                               | Type    | Default      | Optional | Enum |
| ------------------------------- | ------------------------------------------------------------------------- | ------- | ------------ | -------- | ---- |
| signal_name                     |                                                                           | string  |              |          |      |
| production_data                 |                                                                           | mltable |              |          |      |
| metric_names                    | a comma-separated list of metric names to compute                         | string  | groundedness |          |      |
| model_deployment_name           | model name, e.g., name of the deployment for Azure OpenAI                 | string  |              | False    |      |
| sample_rate                     | sample rate for the input dataset, should be greater than 0 and at most 1 | number  |              | True     |      |
| groundedness_rating_threshold   |                                                                           | integer | 3            | True     |      |
| similarity_rating_threshold     |                                                                           | integer | 3            | True     |      |
| relevance_rating_threshold      |                                                                           | integer | 3            | True     |      |
| fluency_rating_threshold        |                                                                           | integer | 3            | True     |      |
| coherence_rating_threshold      |                                                                           | integer | 3            | True     |      |
| groundedness_passrate_threshold |                                                                           | number  | 0.7          | True     |      |
| similarity_passrate_threshold   |                                                                           | number  | 0.7          | True     |      |
| relevance_passrate_threshold    |                                                                           | number  | 0.7          | True     |      |
| fluency_passrate_threshold      |                                                                           | number  | 0.7          | True     |      |
| coherence_passrate_threshold    |                                                                           | number  | 0.7          | True     |      |
| workspace_connection_arm_id     |                                                                           | string  |              | False    |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| signal_output |             | uri_folder |