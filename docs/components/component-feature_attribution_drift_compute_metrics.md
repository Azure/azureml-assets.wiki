## Feature Attribution Drift - Compute Metrics

### Name

feature_attribution_drift_compute_metrics

### Version

0.0.3

### Type

command

### Description 

Feature attribution drift using model monitoring.

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/16

## Inputs 

| Name            | Description | Type    | Default | Optional | Enum |
| --------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_data   |             | mltable |         |          |      |
| production_data |             | mltable |         |          |      |

## Outputs 

| Name                     | Description | Type    |
| ------------------------ | ----------- | ------- |
| feature_attribution_data |             | mltable |

### Code

../src/