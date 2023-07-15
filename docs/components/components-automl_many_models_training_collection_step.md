# AutoML Many Models - Collection Training Results

# automl_many_models_training_collection_step

## Overview 

**Description**:

**Version**: 0.0.1

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/automl_many_models_training_collection_step/version/0.0.1](https://ml.azure.com/registries/azureml/components/automl_many_models_training_collection_step/version/0.0.1)

## Inputs 

| Name                | Description                           | Type       | Default | Optional | Enum |
| ------------------- | ------------------------------------- | ---------- | ------- | -------- | ---- |
| setup_metadata      | Metadata from the setup step.         | uri_folder |         |          |      |
| input_metadata      | The URI folder for prediction status. | uri_folder |         |          |      |
| enable_event_logger | Enable event logger.                  | boolean    | True    | True     |      |

## Outputs 

| Name     | Description                                                                | Type       |
| -------- | -------------------------------------------------------------------------- | ---------- |
| metadata | Collect step data includes the run_info.json and files need for inference. | uri_folder |

### Environment

azureml://registries/azureml/environments/automl-gpu/versions/1