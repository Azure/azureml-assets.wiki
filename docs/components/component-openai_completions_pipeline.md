## OpenAI Completions Pipeline

### README file 

### Component Overview 

**Description**: Pipeline component for OpenAI finetuning workflow

**Version**: 0.0.1

**Type**: pipeline

### YAML Syntax 

## Inputs 

| Name                  | Description                                                                               | Type       | Default | Optional | Enum                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------- | ---------- | ------- | -------- | -------------------------------------------------------------------------------------------- |
| model                 | GPT-3 model engine                                                                        | string     | DaVinci | False    | ['Ada', 'Babbage', 'Curie', 'DaVinci', 'Text-Ada-001', 'Text-Babbage-001', 'Text-Curie-001'] |
| train_dataset         | Input dataset (file or folder). If a folder dataset is passed, includes all nested files. | uri_folder |         | False    |                                                                                              |
| registered_model_name | User-defined registered model name                                                        | string     |         | False    |                                                                                              |

## Outputs 

| Name         | Description                  | Type       |
| ------------ | ---------------------------- | ---------- |
| output_model | Dataset for the output model | uri_folder |

### Parameters 

### Code

### Environment 



### Compute Specifications 

