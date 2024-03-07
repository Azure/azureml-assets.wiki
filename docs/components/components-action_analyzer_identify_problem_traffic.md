# Action Analyzer - Identify Problem Traffic

# action_analyzer_identify_problem_traffic

## Overview 

Separate bad queries into different groups.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/action_analyzer_identify_problem_traffic/version/0.0.1](https://ml.azure.com/registries/azureml/components/action_analyzer_identify_problem_traffic/version/0.0.1)

## Inputs 

| Name                        | Description                                                | Type       | Default    | Optional | Enum |
| --------------------------- | ---------------------------------------------------------- | ---------- | ---------- | -------- | ---- |
| signal_scored_data          | production data with metrics scores from monitoring signal | mltable    |            |          |      |
| signal_output               | violated metrics names                                     | uri_folder |            |          |      |
| signal_name                 | signal name for action                                     | string     |            | False    |      |
| workspace_connection_arm_id | path to the workspace connection                           | string     |            | False    |      |
| model_deployment_name       | model name, e.g., name of the deployment for Azure OpenAI  | string     |            | False    |      |
| prompt_column_name          | prompt column name                                         | string     | prompt     | True     |      |
| completion_column_name      | completion column name                                     | string     | completion | True     |      |

## Outputs 

| Name             | Description | Type    |
| ---------------- | ----------- | ------- |
| data_with_groups |             | mltable |