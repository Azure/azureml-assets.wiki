# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 43

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/43](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/43)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:43

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20260315.v1

RUN apt-get update && apt-get -y upgrade

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

```