## RAI Text Insights

### README file 

### Overview 

**Version**: 0.0.3.preview

**Type**: command

### YAML Syntax 

## Inputs 

| Name                          | Description | Type         | Default | Optional | Enum                                                      |
| ----------------------------- | ----------- | ------------ | ------- | -------- | --------------------------------------------------------- |
| task_type                     |             | string       |         |          | ['text_classification', 'multilabel_text_classification'] |
| model_input                   |             | mlflow_model |         | False    |                                                           |
| model_info                    |             | string       |         | False    |                                                           |
| test_dataset                  |             | mltable      |         |          |                                                           |
| target_column_name            |             | string       |         |          |                                                           |
| maximum_rows_for_test_dataset |             | integer      | 5000    |          |                                                           |
| classes                       |             | string       | []      |          |                                                           |
| enable_explanation            |             | boolean      | True    |          |                                                           |
| enable_error_analysis         |             | boolean      | True    |          |                                                           |
| use_model_dependency          |             | boolean      | False   |          |                                                           |
| use_conda                     |             | boolean      | False   |          |                                                           |

## Outputs 

| Name      | Description | Type |
| --------- | ----------- | ---- |
| dashboard |             | path |
| ux_json   |             | path |

### Parameters 

### Code

../src

### Environment 

azureml://registries/azureml/environments/responsibleai-text-ubuntu20.04-py38-cpu/versions/16

### Compute Specifications 