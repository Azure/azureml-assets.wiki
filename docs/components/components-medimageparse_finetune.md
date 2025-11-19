# MedImageParse Finetune

# medimageparse_finetune

## Overview 

Component to finetune the model using the medical image data

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/medimageparse_finetune/version/0.0.2](https://ml.azure.com/registries/azureml/components/medimageparse_finetune/version/0.0.2)

## Inputs 

| Name                    | Description                              | Type       | Default | Optional | Enum |
| ----------------------- | ---------------------------------------- | ---------- | ------- | -------- | ---- |
| pretrained_mlflow_model | Path to the MLflow model to be imported. | uri_folder |         | False    |      |
| data                    | Path to the test.json file.              | uri_folder |         | False    |      |
| config                  | Path to the test.json file.              | uri_file   |         | False    |      |

## Outputs 

| Name                | Description                                             | Type         |
| ------------------- | ------------------------------------------------------- | ------------ |
| out                 | Path to the output folder where results will be stored. | uri_folder   |
| mlflow_model_folder | Path to save the output model after fine-tuning.        | mlflow_model |

### Environment

azureml://registries/azureml/environments/acft-medimageparse-finetune/versions/2