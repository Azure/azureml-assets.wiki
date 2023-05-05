## Feature Attribution Drift - Compute Metrics

### README file 

### Overview 

**Description**: Feature attribution drift using model monitoring.

**Version**: 0.0.3

**Type**: command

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

### Environment

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/16