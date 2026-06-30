# Chat Completion Model Import

# chat_completion_model_import

## Overview 

Component to import PyTorch / MLFlow model. See [docs](https://aka.ms/azureml/components/chat_completion_model_import) to learn more.

**Version**: 0.0.81

**View in Studio**: [https://ml.azure.com/registries/azureml/components/chat_completion_model_import/version/0.0.81](https://ml.azure.com/registries/azureml/components/chat_completion_model_import/version/0.0.81)

## Inputs 

huggingface id

NOTE The pytorch_model_path or mlflow_model_path takes precedence over huggingface_id

| Name           | Description                                                                                                                                                                                                                                                                                                                                            | Type   | Default | Optional | Enum |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------ | ------- | -------- | ---- |
| huggingface_id | The string can be any valid Hugging Face id from the [Hugging Face models webpage](https://huggingface.co/models?pipeline_tag=text-generation&sort=downloads). Models from Hugging Face are subject to third party license terms available on the Hugging Face model details page. It is your responsibility to comply with the model's license terms. | string |         | True     |      |

PyTorch model as input This is nothing but huggingface model folder. Here's the link to the example model folder - [bert-base-uncased](https://huggingface.co/bert-base-uncased/tree/main). Additionally, the model folder **MUST** contain the file `finetune_args.json` with *model_name_or_path* as one of the keys of the dictionary

| Name               | Description              | Type         | Default | Optional | Enum |
| ------------------ | ------------------------ | ------------ | ------- | -------- | ---- |
| pytorch_model_path | Pytorch model asset path | custom_model |         | True     |      |

MLflow model as an input This is also a huggingface model folder expect that the folder structure is slightly different. You could invoke a model import pipeline to convert the standard huggingface model into MLflow format. Please refer to this [notebook](https://aka.ms/azureml-import-model) for steps to do the same NOTE The pytorch_model_path take priority over mlflow_model_path, in case both inputs are passed

| Name              | Description             | Type         | Default | Optional | Enum |
| ----------------- | ----------------------- | ------------ | ------- | -------- | ---- |
| mlflow_model_path | MLflow model asset path | mlflow_model |         | True     |      |

Output of validation component

| Name              | Description        | Type     | Default | Optional | Enum |
| ----------------- | ------------------ | -------- | ------- | -------- | ---- |
| validation_output | Validation status. | uri_file |         | True     |      |

User-provided finetune config (e.g. chat_special_tokens for ChatCompletion)

| Name                 | Description                                                                                                                                                                                                                                      | Type     | Default | Optional | Enum |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ------- | -------- | ---- |
| finetune_config_path | Path to a JSON finetune config used to supply settings such as chat_special_tokens for ChatCompletion when finetuning a raw Hugging Face model that does not bundle a finetune config. Takes precedence over any config packaged with the model. | uri_file |         | True     |      |

## Outputs 

| Name       | Description                                                                                   | Type       |
| ---------- | --------------------------------------------------------------------------------------------- | ---------- |
| output_dir | Path to output directory which contains the component metadata and the model artifacts folder | uri_folder |

### Environment

azureml://registries/azureml/environments/acft-hf-nlp-gpu/versions/112