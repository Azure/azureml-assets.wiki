# Dataset Downloader

# dataset_downloader

## Overview 

**Description**: Downloads the dataset onto blob store.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/dataset_downloader/version/0.0.1](https://ml.azure.com/registries/azureml/components/dataset_downloader/version/0.0.1)

## Inputs 

| Name          | Description                                                                                                                                                          | Type   | Default | Optional | Enum |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ------- | -------- | ---- |
| dataset_name  | Name of the dataset to download from HuggingFace; must be null if url is specified.                                                                                  | string |         | True     |      |
| configuration | If a specific sub-dataset of the HuggingFace dataset to download, specify the configuration name; specify 'all' to download all configurations. Else, leave it null. | string |         | True     |      |
| split         | If a specific split of the HuggingFace dataset to download, specify the split name; specify 'all' to download all splits. Leave it null if url is specified.         | string |         | True     |      |
| url           | URL of the dataset to download. Must be null if dataset_name is specified.                                                                                           | string |         | True     |      |

## Outputs 

| Name           | Description                                                 | Type       |
| -------------- | ----------------------------------------------------------- | ---------- |
| output_dataset | Path to the directory where the dataset will be downloaded. | uri_folder |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest