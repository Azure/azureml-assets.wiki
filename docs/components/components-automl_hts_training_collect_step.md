# AutoML HTS - Collection Training Results

# automl_hts_training_collect_step

## Overview 

**Description**:

**Version**: 0.0.1

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/automl_hts_training_collect_step/version/0.0.1](https://ml.azure.com/registries/azureml/components/automl_hts_training_collect_step/version/0.0.1)

## Inputs 

| Name                | Description               | Type       | Default | Optional | Enum |
| ------------------- | ------------------------- | ---------- | ------- | -------- | ---- |
| setup_metadata      | Metadata from setup step. | uri_folder |         |          |      |
| input_metadata      | Metadata from train step. | uri_folder |         |          |      |
| enable_event_logger | Enable event logger.      | boolean    | True    | True     |      |

## Outputs 

| Name     | Description                                 | Type       |
| -------- | ------------------------------------------- | ---------- |
| metadata | Output metadata that contains train status. | uri_folder |

### Environment

azureml://registries/azureml/environments/automl-gpu/versions/1