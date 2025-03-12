# Package Classification Model

# medimage_embedding_adapter_merge

## Overview 

Integrate labels and generates classification model

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/medimage_embedding_adapter_merge/version/0.0.1](https://ml.azure.com/registries/azureml/components/medimage_embedding_adapter_merge/version/0.0.1)

## Inputs 



| Name         | Description                    | Type         | Default | Optional | Enum |
| ------------ | ------------------------------ | ------------ | ------- | -------- | ---- |
| mlflow_model | Integrated Mlflow Model Asset. | mlflow_model |         | True     |      |
| label_file   | Path to the label file.        | uri_file     |         | False    |      |

## Outputs 

| Name       | Description                     | Type         |
| ---------- | ------------------------------- | ------------ |
| output_dir | Folder to store model metadata. | mlflow_model |

### Environment

azureml://registries/azureml/environments/acft-medimageinsight-embedding-generator/versions/1