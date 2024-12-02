# Model Monitor - Compute Histogram Buckets

# model_monitor_compute_histogram_buckets

## Overview 

Compute histogram buckets given up to two datasets.

**Version**: 0.3.22

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_monitor_compute_histogram_buckets/version/0.3.22](https://ml.azure.com/registries/azureml/components/model_monitor_compute_histogram_buckets/version/0.3.22)

## Inputs 

| Name                          | Description | Type    | Default | Optional | Enum |
| ----------------------------- | ----------- | ------- | ------- | -------- | ---- |
| input_data_1                  |             | mltable |         |          |      |
| input_data_2                  |             | mltable |         | True     |      |
| override_numerical_features   |             | string  |         | True     |      |
| override_categorical_features |             | string  |         | True     |      |

## Outputs 

| Name              | Description | Type    |
| ----------------- | ----------- | ------- |
| histogram_buckets |             | mltable |