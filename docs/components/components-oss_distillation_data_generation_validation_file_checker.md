# OSS Distillation Validation File Checker Component

# oss_distillation_data_generation_validation_file_checker

## Overview 

Component to Check if the validation file is present or not

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/oss_distillation_data_generation_validation_file_checker/version/0.0.1](https://ml.azure.com/registries/azureml/components/oss_distillation_data_generation_validation_file_checker/version/0.0.1)

## Inputs 

Inputs

| Name                 | Description                                                                                                               | Type     | Default | Optional | Enum |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------- | ------- | -------- | ---- |
| validation_file_path | Path to the registered validation data asset. The supported data formats are `jsonl`, `json`, `csv`, `tsv` and `parquet`. | uri_file |         | True     |      |

## Outputs 

| Name   | Description | Type    |
| ------ | ----------- | ------- |
| output |             | boolean |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest