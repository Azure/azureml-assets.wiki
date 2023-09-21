# Data Drift - Compute Metrics

# data_drift_compute_metrics_command

## Overview 

**Description**: Compute data drift metrics given a baseline and a deployment's model data input.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/data_drift_compute_metrics_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/data_drift_compute_metrics_command/version/0.0.2)

## Inputs 

| Name                  | Description | Type    | Default | Optional | Enum |
| --------------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_dataset      |             | mltable |         |          |      |
| production_dataset    |             | mltable |         |          |      |
| feature_names         |             | mltable |         |          |      |
| numerical_metric      |             | string  |         |          |      |
| categorical_metric    |             | string  |         |          |      |
| categorical_threshold |             | number  |         |          |      |
| numerical_threshold   |             | number  |         |          |      |

## Outputs 

| Name           | Description | Type    |
| -------------- | ----------- | ------- |
| signal_metrics |             | mltable |

### Environment

azureml:model_monitor_spark_standalone:1