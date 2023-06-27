# Convert Hugging face models to MLFlow

# convert_model_to_mlflow

## Overview 

**Description**: Component converts Huggingface models to MLFlow model packaging format

**Version**: 0.0.6

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/convert_model_to_mlflow/version/0.0.6](https://ml.azure.com/registries/azureml/components/convert_model_to_mlflow/version/0.0.6)

## Inputs 

| Name                    | Description                                                                                                                                                                    | Type       | Default      | Optional | Enum                                                                                                                                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | ------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| model_id                | Huggingface model id (https://huggingface.co/<model_id>). A required parameter for transformers flavor. Can be provided as input here or in model_download_metadata JSON file. | string     |              | True     |                                                                                                                                                                                                                                 |
| mlflow_flavor           | Mlflow flavor to convert model into. Please note that, mmlab_pyfunc flavor is only supported for image object detection models.                                                | string     | transformers | False    | ['transformers', 'mmlab_pyfunc']                                                                                                                                                                                                |
| task_name               | A Hugging face task on which model was trained on. A required parameter for transformers mlflow flavor. Can be provided as input here or in model_download_metadata JSON file. | string     |              | True     | ['text-classification', 'fill-mask', 'token-classification', 'question-answering', 'summarization', 'text-generation', 'text-classification', 'translation', 'image-classification', 'image-object-detection', 'text-to-image'] |
| model_download_metadata | JSON file containing model download details.                                                                                                                                   | uri_file   |              | True     |                                                                                                                                                                                                                                 |
| model_path              | Path to the model.                                                                                                                                                             | uri_folder |              | False    |                                                                                                                                                                                                                                 |
| license_file_path       | Path to the license file                                                                                                                                                       | uri_file   |              | True     |                                                                                                                                                                                                                                 |

## Outputs 

| Name                  | Description                                           | Type         |
| --------------------- | ----------------------------------------------------- | ------------ |
| mlflow_model_folder   | Output path for the converted MLFlow model.           | mlflow_model |
| model_import_job_path | JSON file containing model job path for model lineage | uri_file     |

### Environment

azureml://registries/azureml/environments/model-management/versions/9