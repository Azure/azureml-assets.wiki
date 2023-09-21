# Model Monitor - Compute Histogram Buckets

# model_monitor_compute_histogram_buckets_command

## Overview 

**Description**: Compute histogram buckets given up to two datasets.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_compute_histogram_buckets_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/model_monitor_compute_histogram_buckets_command/version/0.0.2)

## Inputs 

| Name         | Description | Type    | Default | Optional | Enum |
| ------------ | ----------- | ------- | ------- | -------- | ---- |
| input_data_1 |             | mltable |         |          |      |
| input_data_2 |             | mltable |         | True     |      |

## Outputs 

| Name              | Description | Type    |
| ----------------- | ----------- | ------- |
| histogram_buckets |             | mltable |

### Environment

azureml:model_monitor_spark_standalone:1