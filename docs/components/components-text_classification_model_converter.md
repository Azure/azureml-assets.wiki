# Text Classification Model Converter

# text_classification_model_converter

## Overview 

Component to convert the text classification finetune job output from pytorch to mlflow model

**Version**: 0.0.51

**View in Studio**: [https://ml.azure.com/registries/azureml/components/text_classification_model_converter/version/0.0.51](https://ml.azure.com/registries/azureml/components/text_classification_model_converter/version/0.0.51)

## Inputs 

| Name       | Description                                                           | Type       | Default | Optional | Enum |
| ---------- | --------------------------------------------------------------------- | ---------- | ------- | -------- | ---- |
| model_path | Pytorch model asset path. Pass the finetune job pytorch model output. | uri_folder |         | False    |      |

Validation parameters

| Name              | Description                                     | Type   | Default | Optional | Enum |
| ----------------- | ----------------------------------------------- | ------ | ------- | -------- | ---- |
| system_properties | Validation parameters propagated from pipeline. | string |         | True     |      |

## Outputs 

| Name                | Description                                                       | Type         |
| ------------------- | ----------------------------------------------------------------- | ------------ |
| mlflow_model_folder | Output folder containing _best_ finetuned model in mlflow format. | mlflow_model |

### Environment

azureml://registries/azureml/environments/acft-hf-nlp-gpu/versions/62