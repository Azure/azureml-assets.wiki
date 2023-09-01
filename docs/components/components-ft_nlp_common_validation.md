# Common Validation Component

# ft_nlp_common_validation

## Overview 

**Description**: Component to validate the finetune job against Validation Service

**Version**: 0.0.17

**View in Studio**: [https://ml.azure.com/registries/azureml/components/ft_nlp_common_validation/version/0.0.17](https://ml.azure.com/registries/azureml/components/ft_nlp_common_validation/version/0.0.17)

## Inputs 

| Name              | Description                                                                                                                                                                                                                                                                                   | Type         | Default    | Optional | Enum |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ---------- | -------- | ---- |
| mlflow_model_path | MLflow model asset path. Special characters like \ and ' are invalid in the parameter value.                                                                                                                                                                                                  | mlflow_model |            | True     |      |
| compute_finetune  | compute to be used for model_eavaluation eg. provide 'FT-Cluster' if your compute is named 'FT-Cluster'. Special characters like \ and ' are invalid in the parameter value. If compute cluster name is provided, instance_type field will be ignored and the respective cluster will be used | string       | serverless | True     |      |

## Outputs 

| Name            | Description        | Type     |
| --------------- | ------------------ | -------- |
| validation_info | Validation status. | uri_file |

### Environment

azureml://registries/azureml/environments/acft-hf-nlp-gpu/versions/21