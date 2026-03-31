# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 44

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/44](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/44)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:44

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20260329.v1

# Security: upgrade all OS packages to patch USN vulnerabilities
RUN apt-get update && apt-get -y upgrade && apt-get clean && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

```