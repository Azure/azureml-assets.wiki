# Feature Attribution Drift - Signal Monitor

# feature_attribution_drift_signal_monitor_command

## Overview 

**Description**: Computes the feature attribution between a baseline and production data assets.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/feature_attribution_drift_signal_monitor_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/feature_attribution_drift_signal_monitor_command/version/0.0.2)

## Inputs 

| Name                 | Description | Type    | Default | Optional | Enum |
| -------------------- | ----------- | ------- | ------- | -------- | ---- |
| monitor_name         |             | string  |         |          |      |
| signal_name          |             | string  |         |          |      |
| target_data          |             | mltable |         |          |      |
| baseline_data        |             | mltable |         |          |      |
| target_column        |             | string  |         |          |      |
| task_type            |             | string  |         | True     |      |
| monitor_current_time |             | string  |         |          |      |
| notification_emails  |             | string  |         | True     |      |

## Outputs 

| Name          | Description | Type    |
| ------------- | ----------- | ------- |
| signal_output |             | mltable |