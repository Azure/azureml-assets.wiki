# Framework Selector for Image Tasks

# image_framework_selector

## Overview 

**Description**: Framework selector control flow component for image tasks

**Version**: 0.0.7

**View in Studio**: [https://ml.azure.com/registries/azureml/components/image_framework_selector/version/0.0.7](https://ml.azure.com/registries/azureml/components/image_framework_selector/version/0.0.7)

## Inputs 

| Name       | Description                                                                     | Type   | Default | Optional | Enum                                                                              |
| ---------- | ------------------------------------------------------------------------------- | ------ | ------- | -------- | --------------------------------------------------------------------------------- |
| task_type  | Image task type.                                                                | string |         | False    | ['image-classification', 'image-object-detection', 'image-instance-segmentation'] |
| model_name | Name of the model. Framework will be selected based on the model_name provided. | string |         | True     |                                                                                   |

## Outputs 

| Name   | Description | Type    |
| ------ | ----------- | ------- |
| output |             | boolean |

### Environment

azureml://registries/azureml/environments/acpt-automl-image-framework-selector-gpu/versions/2