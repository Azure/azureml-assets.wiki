# Data Quality - Data Statistics

# data_quality_data_statistics

## Overview 

Compute data statistics leveraged by the data quality monitor.

**Version**: 0.3.26

**View in Studio**: [https://ml.azure.com/registries/azureml/components/data_quality_data_statistics/version/0.3.26](https://ml.azure.com/registries/azureml/components/data_quality_data_statistics/version/0.3.26)

## Inputs 

| Name                          | Description | Type    | Default | Optional | Enum |
| ----------------------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_data                 |             | mltable |         |          |      |
| override_numerical_features   |             | string  |         | True     |      |
| override_categorical_features |             | string  |         | True     |      |

## Outputs 

| Name            | Description | Type    |
| --------------- | ----------- | ------- |
| data_statistics |             | mltable |