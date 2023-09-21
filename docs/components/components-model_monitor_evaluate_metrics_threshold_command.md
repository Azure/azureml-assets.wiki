# Model Monitor - Evaluate Metrics Threshold

# model_monitor_evaluate_metrics_threshold_command

## Overview 

**Description**: Evaluate signal metrics against the threshold provided in the monitoring signal.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_evaluate_metrics_threshold_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/model_monitor_evaluate_metrics_threshold_command/version/0.0.2)

## Inputs 

| Name                | Description | Type    | Default | Optional | Enum |
| ------------------- | ----------- | ------- | ------- | -------- | ---- |
| signal_metrics      |             | mltable |         |          |      |
| signal_name         |             | string  |         |          |      |
| notification_emails |             | string  |         | True     |      |

### Environment

azureml:model_monitor_spark_standalone:1