# MedImageInsight Embedding Generation

# medimageinsight_embedding_generation

## Overview 

To generate embeddings for medical images.

**Version**: 0.0.2

**View in Studio**: [https://ml.azure.com/registries/azureml/components/medimageinsight_embedding_generation/version/0.0.2](https://ml.azure.com/registries/azureml/components/medimageinsight_embedding_generation/version/0.0.2)

## Inputs 

| Name                                         | Description                                       | Type         | Default | Optional | Enum |
| -------------------------------------------- | ------------------------------------------------- | ------------ | ------- | -------- | ---- |
| image_tsv                                    | Path to the image TSV file.                       | uri_file     |         | False    |      |
| mlflow_model_path                            | Path to the MLflow model to be imported.          | mlflow_model |         | False    |      |
| image_standardization_jpeg_compression_ratio | JPEG compression ratio for image standardization. | integer      | 75      | True     |      |
| image_standardization_image_size             | Image size for standardization.                   | integer      | 512     | True     |      |

## Outputs 

| Name       | Description                           | Type       |
| ---------- | ------------------------------------- | ---------- |
| output_pkl | Path to the output training PKL file. | uri_folder |

### Environment

azureml://registries/azureml/environments/acft-medimageinsight-embedding-generator/versions/31