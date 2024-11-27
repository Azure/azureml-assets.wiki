# OSS Distillation Data Generation Input File Selector

# oss_distillation_data_generation_file_selector

## Overview 

Component to select the Batch Scoring Selector based on the task type

**Version**: 0.0.1

### Tags 

`codegenBy : dsl.condition_output` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/oss_distillation_data_generation_file_selector/version/0.0.1](https://ml.azure.com/registries/azureml/components/oss_distillation_data_generation_file_selector/version/0.0.1)

## Inputs 

| Name                                 | Description | Type       | Default | Optional | Enum |
| ------------------------------------ | ----------- | ---------- | ------- | -------- | ---- |
| generated_batch_train_file_path      |             | uri_folder |         | True     |      |
| generated_batch_validation_file_path |             | uri_folder |         | True     |      |
| generated_train_file_path            |             | uri_folder |         | True     |      |
| generated_validation_file_path       |             | uri_folder |         | True     |      |
| condition                            |             | boolean    | False   | False    |      |

## Outputs 

| Name                          | Description | Type     |
| ----------------------------- | ----------- | -------- |
| ft_input_train_file_path      |             | uri_file |
| ft_input_validation_file_path |             | uri_file |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest