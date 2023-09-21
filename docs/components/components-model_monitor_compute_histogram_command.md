# Model Monitor - Compute Histogram

# model_monitor_compute_histogram_command

## Overview 

**Description**: Compute a histogram given an input data and associated histogram buckets.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_compute_histogram_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/model_monitor_compute_histogram_command/version/0.0.2)

## Inputs 

| Name              | Description | Type    | Default | Optional | Enum |
| ----------------- | ----------- | ------- | ------- | -------- | ---- |
| input_data        |             | mltable |         |          |      |
| histogram_buckets |             | mltable |         |          |      |

## Outputs 

| Name      | Description | Type    |
| --------- | ----------- | ------- |
| histogram |             | mltable |

### Environment

azureml:model_monitor_spark_standalone:1