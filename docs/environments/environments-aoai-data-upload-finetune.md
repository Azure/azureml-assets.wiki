# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 42

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/42](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/42)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:42

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20260303.v5

RUN apt-get update && apt-get -y upgrade

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

```