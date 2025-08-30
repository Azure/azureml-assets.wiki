# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 36

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/36](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/36)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:36

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20250828.v1

RUN apt-get update && apt-get -y upgrade
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

RUN pip install mlflow==3.1.0
```