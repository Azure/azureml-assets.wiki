# LLM - Existing ACS Pipeline (Only Test Data)

# llm_ingest_existing_acs_qa_only

## Overview 

**Description**: Single job pipeline to import embedded data from ACS index, and create MlIndex, generate test/prompt data, and create PF

**Version**: 0.0.10

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/components/llm_ingest_existing_acs_qa_only/version/0.0.10](https://ml.azure.com/registries/azureml/components/llm_ingest_existing_acs_qa_only/version/0.0.10)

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

Embedding connection

| Name                 | Description                                                                               | Type   | Default | Optional | Enum |
| -------------------- | ----------------------------------------------------------------------------------------- | ------ | ------- | -------- | ---- |
| embedding_connection | Azure OpenAI workspace connection ARM ID for what embeddings were used to embed ACS index | string |         | True     |      |

## Outputs 

| Name                   | Description                                       | Type       |
| ---------------------- | ------------------------------------------------- | ---------- |
| data_generation_output | Folder containing the QA Generation test dataset. | uri_folder |

defaults: compute: azureml:cpu-cluster

| Name | Description | Type |
| ---- | ----------- | ---- |