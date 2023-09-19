# Model Monitor - Output Metrics

# model_monitor_output_metrics_command

## Overview 

**Description**: Output the computed model monitor metrics to the default datastore.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_output_metrics_command/version/0.0.1](https://ml.azure.com/registries/azureml/components/model_monitor_output_metrics_command/version/0.0.1)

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