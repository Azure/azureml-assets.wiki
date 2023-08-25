# Dataset Sampler

# dataset_sampler

## Overview 

**Description**: Samples a dataset containing JSONL file(s).

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/dataset_sampler/version/0.0.1](https://ml.azure.com/registries/azureml/components/dataset_sampler/version/0.0.1)

## Inputs 

| Name           | Description                                                                                                                                             | Type       | Default | Optional | Enum                       |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------- | -------- | -------------------------- |
| dataset        | Path to the input directory or .jsonl file from which the data will be sampled.                                                                         | uri_folder |         | False    |                            |
| sampling_style | The sampling method to use. Use `head` to sample from beginning of the file, `tail` to sample from the end of the file and `random` to sample randomly. | string     | head    | False    | ['random', 'head', 'tail'] |
| sampling_ratio | Portion of the dataset to be sampled; must be a float in (0,1]; must be null if `n_samples` is specified.                                               | number     |         | True     |                            |
| n_samples      | Absolute number of samples to be taken (alternative to `sampling_ratio`); must be null if `sampling_ratio` is specified.                                | integer    |         | True     |                            |
| random_seed    | Random seed for sampling mode; if not specified, 0 is used. Used only when `sampling_style` is `random`.                                                | integer    |         | True     |                            |

## Outputs 

| Name           | Description                   | Type       |
| -------------- | ----------------------------- | ---------- |
| output_dataset | Path to the output directory. | uri_folder |

### Environment

azureml://registries/azureml/environments/model-evaluation/labels/latest