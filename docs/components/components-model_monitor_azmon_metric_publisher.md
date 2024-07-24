# Model Monitor - Azure Monitor Metric Publisher

# model_monitor_azmon_metric_publisher

## Overview 

Azure Monitor Publisher for the computed model monitor metrics.

**Version**: 0.3.24

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_azmon_metric_publisher/version/0.3.24](https://ml.azure.com/registries/azureml/components/model_monitor_azmon_metric_publisher/version/0.3.24)

## Inputs 

| Name                                     | Description | Type    | Default         | Optional | Enum |
| ---------------------------------------- | ----------- | ------- | --------------- | -------- | ---- |
| signal_metrics                           |             | mltable |                 |          |      |
| monitor_name                             |             | string  |                 |          |      |
| signal_name                              |             | string  |                 |          |      |
| data_window_start                        |             | string  |                 |          |      |
| data_window_end                          |             | string  |                 |          |      |
| user_assigned_managed_identity_client_id |             | string  |                 |          |      |
| instance_type                            |             | string  | standard_e4s_v3 | True     |      |