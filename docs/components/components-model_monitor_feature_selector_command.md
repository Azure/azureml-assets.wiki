# Model Monitor - Feature Selector

# model_monitor_feature_selector_command

## Overview 

**Description**: Selects features to compute signal metrics on.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_feature_selector_command/version/0.0.1](https://ml.azure.com/registries/azureml/components/model_monitor_feature_selector_command/version/0.0.1)

## Inputs 

| Name               | Description | Type    | Default | Optional | Enum |
| ------------------ | ----------- | ------- | ------- | -------- | ---- |
| input_data_1       |             | mltable |         |          |      |
| input_data_2       |             | mltable |         | True     |      |
| filter_type        |             | string  |         |          |      |
| filter_value       |             | string  |         |          |      |
| feature_importance |             | mltable |         | True     |      |

## Outputs 

| Name          | Description | Type    |
| ------------- | ----------- | ------- |
| feature_names |             | mltable |