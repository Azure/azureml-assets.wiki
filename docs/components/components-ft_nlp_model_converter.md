# Common Model Converter

# ft_nlp_model_converter

## Overview 

**Description**: Component to convert the finetune job output to pytorch and mlflow model

**Version**: 0.0.21

**View in Studio**: [https://ml.azure.com/registries/azureml/components/ft_nlp_model_converter/version/0.0.21](https://ml.azure.com/registries/azureml/components/ft_nlp_model_converter/version/0.0.21)

## Inputs 

| Name            | Description                                                                 | Type         | Default | Optional | Enum |
| --------------- | --------------------------------------------------------------------------- | ------------ | ------- | -------- | ---- |
| model_path      | Pytorch model asset path. Pass the finetune job pytorch model output.       | uri_folder   |         | False    |      |
| converted_model | Exisiting converted MlFlow path. Pass the finetune job mlflow model output. | mlflow_model |         | True     |      |

## Outputs 

| Name       | Description                                                       | Type         |
| ---------- | ----------------------------------------------------------------- | ------------ |
| output_dir | output folder containing _best_ finetuned model in mlflow format. | mlflow_model |

### Environment

azureml://registries/azureml/environments/acft-hf-nlp-gpu/versions/25