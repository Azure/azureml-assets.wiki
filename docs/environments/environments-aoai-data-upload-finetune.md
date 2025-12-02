# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 40

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/40](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/40)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:40

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20251130.v1

RUN apt-get update && apt-get -y upgrade
RUN pip install --upgrade "pip>=25.3"

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

RUN pip install mlflow==3.1.0 "starlette>=0.49.1"
```