# Gather RAI Insights Dashboard

# microsoft_azureml_rai_tabular_insight_gather

## Overview 

**Description**: Gather RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

**Version**: 0.8.0

**View in Studio**: [https://ml.azure.com/registries/azureml/components/microsoft_azureml_rai_tabular_insight_gather/version/0.8.0](https://ml.azure.com/registries/azureml/components/microsoft_azureml_rai_tabular_insight_gather/version/0.8.0)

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

### Environment

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/21