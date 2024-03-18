# aoai-proxy-components

## Overview 

Environment used by proxy AOAI components

**Version**: 2

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-proxy-components/version/2](https://ml.azure.com/registries/azureml/environments/aoai-proxy-components/version/2)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-proxy-components:2

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04

RUN apt-get update && apt-get -y upgrade
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir
```