# Model Monitor - Data Joiner

# model_monitor_data_joiner_command

## Overview 

**Description**: Joins two data assets on the given columns for model monitor.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_data_joiner_command/version/0.0.1](https://ml.azure.com/registries/azureml/components/model_monitor_data_joiner_command/version/0.0.1)

## Inputs 

| Name              | Description | Type    | Default | Optional | Enum |
| ----------------- | ----------- | ------- | ------- | -------- | ---- |
| left_input_data   |             | mltable |         |          |      |
| left_join_column  |             | string  |         |          |      |
| right_input_data  |             | mltable |         |          |      |
| right_join_column |             | string  |         |          |      |

## Outputs 

| Name        | Description | Type    |
| ----------- | ----------- | ------- |
| joined_data |             | mltable |