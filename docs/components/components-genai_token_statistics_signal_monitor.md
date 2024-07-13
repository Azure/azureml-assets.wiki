# GenAI Token Statistics - Signal Monitor

# genai_token_statistics_signal_monitor

## Overview 

Computes the token and cost metrics over LLM outputs.

**Version**: 0.0.12

**View in Studio**: [https://ml.azure.com/registries/azureml/components/genai_token_statistics_signal_monitor/version/0.0.12](https://ml.azure.com/registries/azureml/components/genai_token_statistics_signal_monitor/version/0.0.12)

## Inputs 

| Name                 | Description | Type    | Default         | Optional | Enum |
| -------------------- | ----------- | ------- | --------------- | -------- | ---- |
| monitor_name         |             | string  |                 |          |      |
| signal_name          |             | string  |                 |          |      |
| production_data      |             | mltable |                 |          |      |
| monitor_current_time |             | string  |                 |          |      |
| notification_emails  |             | string  |                 | True     |      |
| instance_type        |             | string  | standard_e4s_v3 | True     |      |

## Outputs 

| Name          | Description | Type       |
| ------------- | ----------- | ---------- |
| signal_output |             | uri_folder |