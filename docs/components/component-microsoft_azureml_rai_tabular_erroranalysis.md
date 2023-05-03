## Add Error Analysis to RAI Insights Dashboard

### Name

microsoft_azureml_rai_tabular_erroranalysis

### Version

0.7.0

### Type

command

### Description 

Add Error Analysis to RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

### Environment 

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/16

## Inputs 

| Name                   | Description | Type    | Default | Optional | Enum |
| ---------------------- | ----------- | ------- | ------- | -------- | ---- |
| rai_insights_dashboard |             | path    |         |          |      |
| max_depth              |             | integer | 3       |          |      |
| num_leaves             |             | integer | 31      |          |      |
| min_child_samples      |             | integer | 20      |          |      |
| filter_features        |             | string  | null    |          |      |

## Outputs 

| Name           | Description | Type |
| -------------- | ----------- | ---- |
| error_analysis |             | path |

### Code

../src/