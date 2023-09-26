# Data Quality - Metrics Joiner

# data_quality_metrics_joiner_command

## Overview 

**Description**: Join baseline and target data quality metrics into a single output.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/data_quality_metrics_joiner_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/data_quality_metrics_joiner_command/version/0.0.2)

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

### Environment

azureml:model_monitor_spark_standalone:2