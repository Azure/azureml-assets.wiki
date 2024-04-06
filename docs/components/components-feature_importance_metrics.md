# Feature importance

# feature_importance_metrics

## Overview 

Feature importance for model monitoring.

**Version**: 0.3.17

**View in Studio**: [https://ml.azure.com/registries/azureml/components/feature_importance_metrics/version/0.3.17](https://ml.azure.com/registries/azureml/components/feature_importance_metrics/version/0.3.17)

## Inputs 

| Name                          | Description | Type    | Default | Optional | Enum |
| ----------------------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_data                 |             | mltable |         |          |      |
| target_column                 |             | string  |         | True     |      |
| task_type                     |             | string  |         | True     |      |
| override_numerical_features   |             | string  |         | True     |      |
| override_categorical_features |             | string  |         | True     |      |

## Outputs 

| Name           | Description | Type    |
| -------------- | ----------- | ------- |
| signal_metrics |             | mltable |