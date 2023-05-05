## Add Explanation to RAI Insights Dashboard

### Name

microsoft_azureml_rai_tabular_explanation

### Version

0.7.0

### Type

command

### Description 

Add Explanation to RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/16

## Inputs 

| Name                   | Description | Type   | Default | Optional | Enum |
| ---------------------- | ----------- | ------ | ------- | -------- | ---- |
| comment                |             | string |         |          |      |
| rai_insights_dashboard |             | path   |         |          |      |

## Outputs 

| Name        | Description | Type |
| ----------- | ----------- | ---- |
| explanation |             | path |

### Code

../src/