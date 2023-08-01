# LLM - Existing ACS Pipeline (With Test Data Generation and Auto Prompt)

# llm_ingest_existing_acs

## Overview 

**Description**: Single job pipeline to import embedded data from ACS index, and create MlIndex, generate test/prompt data, and create PF

**Version**: 0.0.23

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_ingest_existing_acs/version/0.0.23](https://ml.azure.com/registries/azureml/components/llm_ingest_existing_acs/version/0.0.23)

## Inputs 

openai settings

| Name               | Description                                                                  | Type   | Default            | Optional | Enum |
| ------------------ | ---------------------------------------------------------------------------- | ------ | ------------------ | -------- | ---- |
| openai_api_type    | Type of OpenAI endpoint hosting model. Defaults to azure for AOAI endpoints. | string | azure              |          |      |
| openai_api_version | Version of OpenAI API to use for communicating with LLM.                     | string | 2023-03-15-preview |          |      |

llm_model config

| Name           | Description                                                                      | Type   | Default                                                                                                                          | Optional | Enum |
| -------------- | -------------------------------------------------------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------- | -------- | ---- |
| llm_config     | JSON describing the LLM provider and model details to use for prompt generation. | string | {"type": "azure_open_ai", "model_name": "gpt-35-turbo", "deployment_name": "gpt-35-turbo", "temperature": 0, "max_tokens": 2000} |          |      |
| llm_connection | Azure OpenAI workspace connection ARM ID                                         | string |                                                                                                                                  | True     |      |

register settings

| Name                    | Description                                                                       | Type   | Default       | Optional | Enum              |
| ----------------------- | --------------------------------------------------------------------------------- | ------ | ------------- | -------- | ----------------- |
| register_outputs        | Boolean to determine whether generated data should be saved as an AzureML Dataset | string | True          |          | ['True', 'False'] |
| embeddings_dataset_name | Name of the vector index                                                          | string | VectorIndexDS | True     |                   |

compute settings

| Name                      | Description                                             | Type    | Default         | Optional | Enum |
| ------------------------- | ------------------------------------------------------- | ------- | --------------- | -------- | ---- |
| serverless_instance_count | Instance count to use for the serverless compute        | integer | 1               | True     |      |
| serverless_instance_type  | The Instance Type to be used for the serverless compute | string  | Standard_E8s_v3 | True     |      |

acs import component

| Name                  | Description                                                       | Type    | Default | Optional | Enum |
| --------------------- | ----------------------------------------------------------------- | ------- | ------- | -------- | ---- |
| acs_import_connection | Azure Cognitive Search workspace connection ARM ID                | string  |         | True     |      |
| acs_import_config     | JSON containing information about the ACS resource                | string  |         |          |      |
| num_docs_to_import    | Number of documents to retreive from ACS for QA/Prompt Generation | integer | 50      |          |      |

Data Chunker

| Name                            | Description                                                                                                                                                                                                                                            | Type    | Default | Optional | Enum              |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- | ------- | -------- | ----------------- |
| chunk_size                      | Chunk size (by token) to pass into the text splitter before performing embeddings                                                                                                                                                                      | integer | 1024    |          |                   |
| chunk_overlap                   | Overlap of content (by token) between the chunks                                                                                                                                                                                                       | integer | 0       |          |                   |
| input_glob                      | Glob pattern to filter files from the input folder. e.g. 'articles/**/*''                                                                                                                                                                              | string  |         | True     |                   |
| max_sample_files                | Number of files read in during QA test data generation                                                                                                                                                                                                 | integer | -1      | True     |                   |
| chunk_prepend_summary           | Whether to include summary of document on top of every chunk for that document.                                                                                                                                                                        | string  | False   | True     | ['True', 'False'] |
| data_source_url                 | The url which can be appended to file names to form citation links for documents                                                                                                                                                                       | string  |         | True     |                   |
| document_path_replacement_regex | A JSON string with two fields, 'match_pattern' and 'replacement_pattern' to be used with re.sub on the source url. e.g. '{"match_pattern": "(.*)/articles/(.*)", "replacement_pattern": "\1/\2"}' would remove '/articles' from the middle of the url. | string  |         | True     |                   |

data generation component

| Name         | Description                                                                              | Type    | Default | Optional | Enum |
| ------------ | ---------------------------------------------------------------------------------------- | ------- | ------- | -------- | ---- |
| dataset_size | Number of question/answer pairs which data generator should produce for model evaluation | integer | 20      | True     |      |

Auto Prompt

| Name                   | Description                                                                                            | Type    | Default        | Optional | Enum                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------ | ------- | -------------- | -------- | ----------------------------------------------------------------------------------------- |
| task_type_for_prompt   | Task type for the prompt. Options: arithmetic, multiple_choice, abstractive                            | string  | abstractive    | True     | ['arithmetic', 'multiple_choice', 'abstractive']                                          |
| text_keys              | Name of key(s) for Input texts in test data. (Pass comma separated key names in case of multiple keys) | string  | question       | True     |                                                                                           |
| answer_key             | Name of key for labels in the test data                                                                | string  | answer         | True     |                                                                                           |
| context_key            | Key for the context in the test data, required only in case of Multiple choice QnA                     | string  | context        | True     |                                                                                           |
| prediction_temperature | Temperature setting passed in to the completion model in AutoPrompt generation                         | number  | 0.0            | True     |                                                                                           |
| prediction_max_tokens  | The maximum token count that can be used for the response.                                             | integer | 500            | True     |                                                                                           |
| prediction_logprobs    | Log probability setting passed into the completion model in AutoPrompt generation.                     | integer | 1              | True     |                                                                                           |
| meta_prompts           | Number of prompts to generate for each meta prompt                                                     | integer | 10             | True     |                                                                                           |
| meta_prompts_best_of   | Number of prompts to generate for each meta prompt                                                     | integer | 100            | True     |                                                                                           |
| primary_metric         | The primary metric used to determine the best prompt during AutoPrompt generation                      | string  | gpt_similarity | False    | ['f1_score', 'bert_f1', 'bert_precision', 'bert_recall', 'exact_match', 'gpt_similarity'] |
| top_k                  | Number of best prompts outputted by autoprompt generation                                              | integer | 3              | True     |                                                                                           |

Embedding connection

| Name                 | Description                                                                               | Type   | Default | Optional | Enum |
| -------------------- | ----------------------------------------------------------------------------------------- | ------ | ------- | -------- | ---- |
| embedding_connection | Azure OpenAI workspace connection ARM ID for what embeddings were used to embed ACS index | string |         | True     |      |

## Outputs 

| Name                   | Description                                       | Type       |
| ---------------------- | ------------------------------------------------- | ---------- |
| data_generation_output | Folder containing the QA Generation test dataset. | uri_folder |
| best_prompt            | File containing the best prompts generated.       | uri_file   |

defaults: compute: azureml:cpu-cluster

| Name | Description | Type |
| ---- | ----------- | ---- |