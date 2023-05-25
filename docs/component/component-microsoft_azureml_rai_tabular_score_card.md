# Generate rai insight score card (Public preview)

# microsoft_azureml_rai_tabular_score_card

## Overview 

**Description**: Generate rai insight score card [Learn More](https://aka.ms/RAIComponents)

**Version**: 0.7.0

**View in Studio**: [https://ml.azure.com/registries/azureml/components/microsoft_azureml_rai_tabular_score_card/version/0.7.0](https://ml.azure.com/registries/azureml/components/microsoft_azureml_rai_tabular_score_card/version/0.7.0)

## Inputs 

| Name                    | Description | Type | Default | Optional | Enum |
| ----------------------- | ----------- | ---- | ------- | -------- | ---- |
| dashboard               |             | path |         |          |      |
| pdf_generation_config   |             | path |         |          |      |
| predefined_cohorts_json |             | path |         | True     |      |

## Outputs 

| Name      | Description | Type |
| --------- | ----------- | ---- |
| scorecard |             | path |

### Environment

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/16