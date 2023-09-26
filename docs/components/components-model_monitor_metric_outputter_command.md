# Model Monitor - Metric Outputter

# model_monitor_metric_outputter_command

## Overview 

**Description**: Output the computed model monitor metrics.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_metric_outputter_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/model_monitor_metric_outputter_command/version/0.0.2)

## Inputs 

| Name             | Description | Type    | Default | Optional | Enum |
| ---------------- | ----------- | ------- | ------- | -------- | ---- |
| monitor_name     |             | string  |         |          |      |
| signal_name      |             | string  |         |          |      |
| signal_metrics   |             | mltable |         |          |      |
| samples_index    |             | mltable |         | True     |      |
| signal_type      |             | string  |         |          |      |
| metric_timestamp |             | string  |         |          |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| signal_output |             | uri_folder |

### Environment

azureml:model_monitor_spark_standalone:1