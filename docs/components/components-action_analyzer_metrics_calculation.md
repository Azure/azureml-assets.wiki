# Action Analyzer - Metrics Calculation

# action_analyzer_metrics_calculation

## Overview 

Calculate futher metrics for generating actions.

**Version**: 0.0.13

**View in Studio**: [https://ml.azure.com/registries/azureml/components/action_analyzer_metrics_calculation/version/0.0.13](https://ml.azure.com/registries/azureml/components/action_analyzer_metrics_calculation/version/0.0.13)

## Inputs 

| Name                        | Description                                               | Type    | Default | Optional | Enum |
| --------------------------- | --------------------------------------------------------- | ------- | ------- | -------- | ---- |
| data_with_groups            |                                                           | mltable |         |          |      |
| model_deployment_name       | model name, e.g., name of the deployment for Azure OpenAI | string  |         | False    |      |
| workspace_connection_arm_id | path to the workspace connection                          | string  |         | False    |      |

## Outputs 

| Name                          | Description | Type    |
| ----------------------------- | ----------- | ------- |
| data_with_action_metric_score |             | mltable |