# Data Quality - Metrics Joiner

# data_quality_metrics_joiner

## Overview 

**Description**: Join baseline and target data quality metrics into a single output.

**Version**: 0.3.0

**View in Studio**: [https://ml.azure.com/registries/azureml/components/data_quality_metrics_joiner/version/0.3.0](https://ml.azure.com/registries/azureml/components/data_quality_metrics_joiner/version/0.3.0)

## Inputs 

| Name                  | Description | Type    | Default | Optional | Enum |
| --------------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_metrics      |             | mltable |         |          |      |
| target_metrics        |             | mltable |         |          |      |
| categorical_threshold |             | number  |         |          |      |
| numerical_threshold   |             | number  |         |          |      |

## Outputs 

| Name           | Description | Type    |
| -------------- | ----------- | ------- |
| signal_metrics |             | mltable |