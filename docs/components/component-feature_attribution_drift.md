## feature_attribution_drift

### README file 

### Overview 

**Description**: Feature attribution drift drift using model monitoring.

**Version**: 0.0.1

**Type**: command

## Inputs 

| Name            | Description | Type    | Default | Optional | Enum |
| --------------- | ----------- | ------- | ------- | -------- | ---- |
| baseline_data   |             | mltable |         |          |      |
| production_data |             | mltable |         |          |      |

## Outputs 

| Name                                  | Description | Type    |
| ------------------------------------- | ----------- | ------- |
| normalized_discounted_cumulative_gain |             | mltable |

### Code

./

### Environment

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/10