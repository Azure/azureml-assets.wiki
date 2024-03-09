# Action Analyzer - Output Actions

# action_analyzer_output_actions

## Overview 

Merge and output actions.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/action_analyzer_output_actions/version/0.0.2](https://ml.azure.com/registries/azureml/components/action_analyzer_output_actions/version/0.0.2)

## Inputs 

| Name                          | Description | Type    | Default | Optional | Enum |
| ----------------------------- | ----------- | ------- | ------- | -------- | ---- |
| action_data                   |             | mltable |         |          |      |
| data_with_action_metric_score |             | mltable |         |          |      |
| model_deployment_name         |             | string  |         | False    |      |
| signal_name                   |             | string  |         |          |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| action_output |             | uri_folder |