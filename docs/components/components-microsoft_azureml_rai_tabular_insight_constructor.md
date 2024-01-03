# RAI Insights Dashboard Constructor

# microsoft_azureml_rai_tabular_insight_constructor

## Overview 

RAI Insights Dashboard Constructor [Learn More](https://aka.ms/RAIComponents)

**Version**: 0.12.0

**View in Studio**: [https://ml.azure.com/registries/azureml/components/microsoft_azureml_rai_tabular_insight_constructor/version/0.12.0](https://ml.azure.com/registries/azureml/components/microsoft_azureml_rai_tabular_insight_constructor/version/0.12.0)

## Inputs 

| Name            | Description | Type         | Default | Optional | Enum                                            |
| --------------- | ----------- | ------------ | ------- | -------- | ----------------------------------------------- |
| title           |             | string       |         |          |                                                 |
| task_type       |             | string       |         |          | ['classification', 'regression', 'forecasting'] |
| model_info_path |             | path         |         | True     |                                                 |
| model_input     |             | mlflow_model |         | True     |                                                 |
| model_info      |             | string       |         | True     |                                                 |
| train_dataset   |             | path         |         |          |                                                 |

Parquet, or MLTable

| Name         | Description | Type | Default | Optional | Enum |
| ------------ | ----------- | ---- | ------- | -------- | ---- |
| test_dataset |             | path |         |          |      |

Parquet, or MLTable

| Name                          | Description | Type    | Default | Optional | Enum |
| ----------------------------- | ----------- | ------- | ------- | -------- | ---- |
| target_column_name            |             | string  |         |          |      |
| maximum_rows_for_test_dataset |             | integer | 5000    |          |      |
| categorical_column_names      |             | string  | []      |          |      |
| classes                       |             | string  | []      |          |      |
| feature_metadata              |             | string  | {}      |          |      |
| use_model_dependency          |             | boolean | False   |          |      |

## Outputs 

| Name                   | Description | Type |
| ---------------------- | ----------- | ---- |
| rai_insights_dashboard |             | path |

### Environment

azureml://registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/versions/39