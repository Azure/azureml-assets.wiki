# Olive Optimizer - GPU

# olive_optimizer_gpu

## Overview 

**Description**: An GPU version optimizer based on "Olive". "Olive" is an easy-to-use hardware-aware model optimization tool that composes industry-leading techniques across model compression, optimization, and compilation. For detailed info please refer to https://github.com/microsoft/Olive

**Version**: 0.0.4

**View in Studio**: [https://ml.azure.com/registries/azureml/components/olive_optimizer_gpu/version/0.0.4](https://ml.azure.com/registries/azureml/components/olive_optimizer_gpu/version/0.0.4)

## Inputs 

| Name      | Description                                                         | Type       | Default | Optional | Enum |
| --------- | ------------------------------------------------------------------- | ---------- | ------- | -------- | ---- |
| config    | A JSON file that provides detailed Olive configurations.            | uri_file   |         | False    |      |
| code_path | A code folder that contains all the files that is needed for Olive. | uri_folder |         | True     |      |
| data      | A folder that contains the data directory that is needed for Olive. | uri_folder |         | True     |      |
| model     | A folder that contains the model that is needed for Olive.          | uri_folder |         | True     |      |

## Outputs 

| Name                 | Description                                                                                   | Type       |
| -------------------- | --------------------------------------------------------------------------------------------- | ---------- |
| optimized_parameters | A folder that contains the inference parameters file(s) for corresponding optimized model(s). | uri_folder |
| optimized_model      | A folder that contains the optimized model(s).                                                | uri_folder |

### Environment

azureml:olive-optimizer-gpu@latest