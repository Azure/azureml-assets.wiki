# acft-transformers-image-gpu

## Overview 

**Description**: Environment used by HuggingFace Transformers Image Finetune components

**Version**: 4

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/4](https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/4)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-transformers-image-gpu:4

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/vision/stable-ubuntu2004-cu117-py38-torch1131:biweekly.202310.3

USER root
RUN apt-get -y update

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

```