# Model Monitor - Metric Outputter

# model_monitor_metric_outputter

## Overview 

**Description**: Output the computed model monitor metrics.

**Version**: 0.3.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_metric_outputter/version/0.3.2](https://ml.azure.com/registries/azureml/components/model_monitor_metric_outputter/version/0.3.2)

## Inputs 

| Name           | Description | Type    | Default | Optional | Enum |
| -------------- | ----------- | ------- | ------- | -------- | ---- |
| signal_metrics |             | mltable |         |          |      |
| signal_name    |             | string  |         |          |      |
| signal_type    |             | string  |         |          |      |
| version        |             | string  |         |          |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| signal_output |             | uri_folder |