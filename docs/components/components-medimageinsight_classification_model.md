# MedImageInsight Classification Model

# medimageinsight_classification_model

## Overview 

Integrate labels and generates classification model

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/medimageinsight_classification_model/version/0.0.2](https://ml.azure.com/registries/azureml/components/medimageinsight_classification_model/version/0.0.2)

## Inputs 



Continual-Finetuning model path

| Name              | Description                                 | Type         | Default | Optional | Enum |
| ----------------- | ------------------------------------------- | ------------ | ------- | -------- | ---- |
| adapter_model     | Classification Model From Adapter Training. | custom_model |         | True     |      |
| mlflow_model      | Integrated Mlflow Model Asset.              | mlflow_model |         | True     |      |
| label_file        | Path to the label file.                     | uri_file     |         | False    |      |
| hidden_dimensions | Number of hidden dimensions.                | integer      | 512     | True     |      |
| input_channels    | Number of input channels.                   | integer      | 1024    | True     |      |

## Outputs 

| Name       | Description                     | Type         |
| ---------- | ------------------------------- | ------------ |
| output_dir | Folder to store model metadata. | mlflow_model |

### Environment

azureml://registries/azureml/environments/acft-medimageinsight-embedding-generator/versions/31