# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 47

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/47](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/47)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:47

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20260528.v1

RUN apt-get update \
    && apt-get install -y --only-upgrade --no-install-recommends libgnutls30t64 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

```