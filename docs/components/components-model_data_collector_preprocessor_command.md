# Model Data Collector - Preprocessor

# model_data_collector_preprocessor_command

## Overview 

**Description**: Filters the data based on the window provided.

**Version**: 0.0.1

**View in Studio**: [https://ml.azure.com/registries/azureml/components/model_data_collector_preprocessor_command/version/0.0.1](https://ml.azure.com/registries/azureml/components/model_data_collector_preprocessor_command/version/0.0.1)

## Inputs 

| Name                   | Description | Type       | Default | Optional | Enum |
| ---------------------- | ----------- | ---------- | ------- | -------- | ---- |
| data_window_end        |             | string     |         |          |      |
| data_window_start      |             | string     |         |          |      |
| input_data             |             | uri_folder |         |          |      |
| extract_correlation_id |             | string     | False   |          |      |

## Outputs 

| Name                    | Description | Type    |
| ----------------------- | ----------- | ------- |
| preprocessed_input_data |             | mltable |