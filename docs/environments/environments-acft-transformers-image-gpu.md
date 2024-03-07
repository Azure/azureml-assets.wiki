# acft-transformers-image-gpu

## Overview 

Environment used by HuggingFace Transformers Image Finetune components

**Version**: 23

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/23](https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/23)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-transformers-image-gpu:23

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2004-cu118-py38-torch212:biweekly.202403.1.v1

USER root
RUN apt-get -y update

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Vulnerability fixes
RUN pip install cryptography==42.0.2

# dummy number to change when needing to force rebuild without changing the definition: 1
```