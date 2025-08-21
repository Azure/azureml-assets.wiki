# Common Model Converter

# ft_nlp_model_converter

## Overview 

Component to convert the finetune job output to pytorch and mlflow model

**Version**: 0.0.77

**View in Studio**: [https://ml.azure.com/registries/azureml/components/ft_nlp_model_converter/version/0.0.77](https://ml.azure.com/registries/azureml/components/ft_nlp_model_converter/version/0.0.77)

## Inputs 

| Name                | Description                                                                                   | Type       | Default | Optional | Enum |
| ------------------- | --------------------------------------------------------------------------------------------- | ---------- | ------- | -------- | ---- |
| model_path          | Pytorch model asset path. Pass the finetune job pytorch model output.                         | uri_folder |         | False    |      |
| model_import_output | Path to output directory which contains the component metadata and the model artifacts folder | uri_folder |         | True     |      |

Validation parameters

| Name              | Description                                     | Type   | Default | Optional | Enum |
| ----------------- | ----------------------------------------------- | ------ | ------- | -------- | ---- |
| system_properties | Validation parameters propagated from pipeline. | string |         | True     |      |

## Outputs 

| Name                | Description                                                       | Type         |
| ------------------- | ----------------------------------------------------------------- | ------------ |
| mlflow_model_folder | Output folder containing _best_ finetuned model in mlflow format. | mlflow_model |

### Environment

azureml://registries/azureml/environments/acft-hf-nlp-gpu/versions/105