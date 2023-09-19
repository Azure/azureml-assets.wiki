# Feature Attribution Drift - Compute Metrics

# feature_attribution_drift_compute_metrics_command

## Overview 

**Description**: Feature attribution drift using model monitoring.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/feature_attribution_drift_compute_metrics_command/version/0.0.1](https://ml.azure.com/registries/azureml/components/feature_attribution_drift_compute_metrics_command/version/0.0.1)

## Inputs 

| Name            | Description | Type    | Default | Optional | Enum |
| --------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_data   |             | mltable |         |          |      |
| production_data |             | mltable |         |          |      |
| target_column   |             | string  |         |          |      |

## Outputs 

| Name           | Description | Type    |
| -------------- | ----------- | ------- |
| signal_metrics |             | mltable |