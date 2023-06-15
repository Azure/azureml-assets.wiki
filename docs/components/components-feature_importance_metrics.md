# Feature importance

# feature_importance_metrics

## Overview 

**Description**: Feature importance for model monitoring.

**Version**: 0.3.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/feature_importance_metrics/version/0.3.1](https://ml.azure.com/registries/azureml/components/feature_importance_metrics/version/0.3.1)

## Inputs 

| Name          | Description | Type    | Default | Optional | Enum |
| ------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_data |             | mltable |         |          |      |
| target_column |             | string  |         | True     |      |
| task_type     |             | string  |         | True     |      |

## Outputs 

| Name           | Description | Type    |
| -------------- | ----------- | ------- |
| signal_metrics |             | mltable |