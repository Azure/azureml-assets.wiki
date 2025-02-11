# Action Analyzer - Output Actions

# action_analyzer_output_actions

## Overview 

Merge and output actions.

**Version**: 0.0.21

**View in Studio**: [https://ml.azure.com/registries/azureml/components/action_analyzer_output_actions/version/0.0.21](https://ml.azure.com/registries/azureml/components/action_analyzer_output_actions/version/0.0.21)

## Inputs 

| Name                          | Description | Type    | Default | Optional | Enum |
| ----------------------------- | ----------- | ------- | ------- | -------- | ---- |
| action_data                   |             | mltable |         |          |      |
| data_with_action_metric_score |             | mltable |         |          |      |
| signal_name                   |             | string  |         |          |      |
| aml_deployment_id             |             | string  |         |          |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| action_output |             | uri_folder |