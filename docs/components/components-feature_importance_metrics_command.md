# Feature importance

# feature_importance_metrics_command

## Overview 

**Description**: Feature importance for model monitoring.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/feature_importance_metrics_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/feature_importance_metrics_command/version/0.0.2)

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

### Environment

azureml:model_monitor_spark_standalone_feature_attribution:1