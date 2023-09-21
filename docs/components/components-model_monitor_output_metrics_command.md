# Model Monitor - Output Metrics

# model_monitor_output_metrics_command

## Overview 

**Description**: Output the computed model monitor metrics to the default datastore.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_output_metrics_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/model_monitor_output_metrics_command/version/0.0.2)

## Inputs 

| Name               | Description | Type    | Default | Optional | Enum |
| ------------------ | ----------- | ------- | ------- | -------- | ---- |
| signal_metrics     |             | mltable |         |          |      |
| monitor_name       |             | string  |         |          |      |
| signal_name        |             | string  |         |          |      |
| signal_type        |             | string  |         |          |      |
| metric_timestamp   |             | string  |         |          |      |
| target_histogram   |             | mltable |         | True     |      |
| baseline_histogram |             | mltable |         | True     |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| signal_output |             | uri_folder |

### Environment

azureml:model_monitor_spark_standalone:1