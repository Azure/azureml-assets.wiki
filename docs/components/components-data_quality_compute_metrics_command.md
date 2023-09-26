# Data Quality - Compute Metrics

# data_quality_compute_metrics_command

## Overview 

**Description**: Compute data quality metrics leveraged by the data quality monitor.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/data_quality_compute_metrics_command/version/0.0.2](https://ml.azure.com/registries/azureml/components/data_quality_compute_metrics_command/version/0.0.2)

## Inputs 

| Name                | Description | Type    | Default                                         | Optional | Enum |
| ------------------- | ----------- | ------- | ----------------------------------------------- | -------- | ---- |
| input_data          |             | mltable |                                                 |          |      |
| data_statistics     |             | mltable |                                                 |          |      |
| feature_names       |             | mltable |                                                 |          |      |
| categorical_metrics |             | string  | DataTypeErrorRate,NullValueRate,OutOfBoundsRate |          |      |
| numerical_metrics   |             | string  | DataTypeErrorRate,NullValueRate,OutOfBoundsRate |          |      |

## Outputs 

| Name           | Description | Type    |
| -------------- | ----------- | ------- |
| signal_metrics |             | mltable |

### Environment

azureml:model_monitor_spark_standalone:2