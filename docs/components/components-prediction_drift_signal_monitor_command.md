# Prediction Drift - Signal Monitor

# prediction_drift_signal_monitor_command

## Overview 

**Description**: Computes the prediction drift between a baseline and a target data assets.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/prediction_drift_signal_monitor_command/version/0.0.1](https://ml.azure.com/registries/azureml/components/prediction_drift_signal_monitor_command/version/0.0.1)

## Inputs 

| Name                  | Description | Type    | Default                       | Optional | Enum |
| --------------------- | ----------- | ------- | ----------------------------- | -------- | ---- |
| signal_name           |             | string  |                               |          |      |
| monitor_name          |             | string  |                               |          |      |
| target_data           |             | mltable |                               |          |      |
| baseline_data         |             | mltable |                               |          |      |
| numerical_metric      |             | string  | NormalizedWassersteinDistance |          |      |
| categorical_metric    |             | string  | JensenShannonDistance         |          |      |
| numerical_threshold   |             | number  | 0.5                           |          |      |
| categorical_threshold |             | number  | 0.5                           |          |      |
| monitor_current_time  |             | string  |                               |          |      |
| filter_type           |             | string  | All                           |          |      |
| filter_value          |             | string  | *                             |          |      |
| notification_emails   |             | string  |                               | True     |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| signal_output |             | uri_folder |