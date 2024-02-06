# OpenAI Finetune Pipeline with Distillation

# openai_distillation_finetune_pipeline

## Overview 

OpenAI Finetune Pipeline with Distillation

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/openai_distillation_finetune_pipeline/version/0.0.1](https://ml.azure.com/registries/azureml/components/openai_distillation_finetune_pipeline/version/0.0.1)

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

Teacher model settings

| Name               | Description        | Type   | Default | Optional | Enum |
| ------------------ | ------------------ | ------ | ------- | -------- | ---- |
| openai_api_type    | OPENAI_API_TYPE    | string |         | False    |      |
| openai_api_base    | OPENAI_API_BASE    | string |         | False    |      |
| openai_api_version | OPENAI_API_VERSION | string |         | False    |      |
| openai_api_key     | OPENAI_API_KEY     | string |         | False    |      |

OpenAI Finetune parameters

| Name                     | Description                                                                                                       | Type    | Default      | Optional | Enum                                                    |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------- | ------- | ------------ | -------- | ------------------------------------------------------- |
| model                    | GPT model engine                                                                                                  | string  | gpt-35-turbo | False    | ['babbage-002', 'davinci-002', 'gpt-35-turbo', 'gpt-4'] |
| registered_model_name    | User-defined registered model name                                                                                | string  |              | False    |                                                         |
| n_epochs                 | Number of training epochs. If set to -1, number of epochs will be determined dynamically based on the input data. | integer | -1           | False    |                                                         |
| learning_rate_multiplier | The learning rate multiplier to use for training.                                                                 | number  | 1.0          | False    |                                                         |
| batch_size               | Global batch size. If set to -1, batch size will be determined dynamically based on the input data.               | integer | -1           | False    |                                                         |

## Outputs 

| Name         | Description                                          | Type       |
| ------------ | ---------------------------------------------------- | ---------- |
| output_model | Dataset with the output model weights (LoRA weights) | uri_folder |