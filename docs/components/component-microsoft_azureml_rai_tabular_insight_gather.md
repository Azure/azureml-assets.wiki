## Gather RAI Insights Dashboard

### Name

microsoft_azureml_rai_tabular_insight_gather

### Version

0.7.0

### Type

command

### Description 

Gather RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/16

## Inputs 

| Name        | Description | Type | Default | Optional | Enum |
| ----------- | ----------- | ---- | ------- | -------- | ---- |
| constructor |             | path |         |          |      |
| insight_1   |             | path |         | True     |      |
| insight_2   |             | path |         | True     |      |
| insight_3   |             | path |         | True     |      |
| insight_4   |             | path |         | True     |      |

## Outputs 

| Name      | Description | Type |
| --------- | ----------- | ---- |
| dashboard |             | path |
| ux_json   |             | path |

### Code

../src/