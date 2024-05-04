# Model Monitor - Output Metrics

# model_monitor_output_metrics

## Overview 

Output the computed model monitor metrics to the default datastore.

**Version**: 0.3.18

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_output_metrics/version/0.3.18](https://ml.azure.com/registries/azureml/components/model_monitor_output_metrics/version/0.3.18)

## Inputs 

| Name                   | Description | Type    | Default | Optional | Enum |
| ---------------------- | ----------- | ------- | ------- | -------- | ---- |
| signal_metrics         |             | mltable |         |          |      |
| monitor_name           |             | string  |         |          |      |
| signal_name            |             | string  |         |          |      |
| signal_type            |             | string  |         |          |      |
| metric_timestamp       |             | string  |         |          |      |
| target_histogram       |             | mltable |         | True     |      |
| baseline_histogram     |             | mltable |         | True     |      |
| feature_importance_all |             | mltable |         | True     |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| signal_output |             | uri_folder |