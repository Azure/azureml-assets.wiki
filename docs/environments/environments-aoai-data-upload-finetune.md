# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 1

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/1](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/1)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:1

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20240325.v1

RUN apt-get update && apt-get -y upgrade
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir
```