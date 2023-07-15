# AutoML Many Models - Collection Inference Results

# automl_many_models_inference_collect_step

## Overview 

**Description**:

**Version**: 0.0.1

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/automl_many_models_inference_collect_step/version/0.0.1](https://ml.azure.com/registries/azureml/components/automl_many_models_inference_collect_step/version/0.0.1)

## Inputs 

| Name                | Description                           | Type       | Default | Optional | Enum |
| ------------------- | ------------------------------------- | ---------- | ------- | -------- | ---- |
| setup_metadata      | Metadata from the setup step.         | uri_folder |         |          |      |
| input_metadata      | The URI folder for prediction status. | uri_folder |         |          |      |
| input_prediction    | The raw prediction URI folder.        | uri_folder |         |          |      |
| enable_event_logger | Enable event logger.                  | boolean    | True    | True     |      |

## Outputs 

| Name               | Description                                                                | Type       |
| ------------------ | -------------------------------------------------------------------------- | ---------- |
| metadata           | The output from the collect step, including run_info.json and predictions. | uri_folder |
| evaluation_configs | Configs that used for evaulation components.                               | uri_file   |
| evaluation_data    | jsonl used for evaluation components.                                      | uri_file   |

### Environment

azureml://registries/azureml/environments/automl-gpu/versions/1