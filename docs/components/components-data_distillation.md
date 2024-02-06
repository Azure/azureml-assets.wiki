# Data Distillation

# data_distillation

## Overview 



**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/data_distillation/version/0.0.1](https://ml.azure.com/registries/azureml/components/data_distillation/version/0.0.1)

## Inputs 



Distillation parameters

| Name                   | Description            | Type    | Default   | Optional | Enum                              |
| ---------------------- | ---------------------- | ------- | --------- | -------- | --------------------------------- |
| distillation_technique | distillation technique | string  | Zero-Shot | False    | ['Zero-Shot', 'Chain-of-Density'] |
| cod_steps              | cod steps              | integer | 4         | False    |                                   |

Task parameters

| Name     | Description | Type   | Default | Optional | Enum |
| -------- | ----------- | ------ | ------- | -------- | ---- |
| text_key | text key    | string |         | False    |      |

Dataset path parameters

| Name                 | Description                                                                                                                                                                                   | Type     | Default | Optional | Enum |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------- | -------- | ---- |
| train_file_path      | Path to the registered training data asset. The supported data formats are `jsonl`, `json`, `csv`, `tsv` and `parquet`. Special characters like \ and ' are invalid in the parameter value.   | uri_file |         | False    |      |
| validation_file_path | Path to the registered validation data asset. The supported data formats are `jsonl`, `json`, `csv`, `tsv` and `parquet`. Special characters like \ and ' are invalid in the parameter value. | uri_file |         | True     |      |

## Outputs 

| Name                         | Description                                               | Type       |
| ---------------------------- | --------------------------------------------------------- | ---------- |
| distilled_train_dataset      | Output folder containing distilled train.jsonl file.      | uri_folder |
| distilled_validation_dataset | Output folder containing distilled validation.jsonl file. | uri_folder |
| distilled_test_dataset       | Output folder containing distilled test.jsonl file.       | uri_folder |

### Environment

azureml:distillation@latest