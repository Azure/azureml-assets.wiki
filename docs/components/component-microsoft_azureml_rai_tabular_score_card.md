## Generate rai insight score card (Public preview)

### Name

microsoft_azureml_rai_tabular_score_card

### Version

0.7.0

### Type

command

### Description 

Generate rai insight score card [Learn More](https://aka.ms/RAIComponents)

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/16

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

### Code

../src/