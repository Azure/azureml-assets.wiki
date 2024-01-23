# acft-multimodal-gpu

## Overview 

Environment used by Multimodal classification Finetune components

**Version**: 10

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-multimodal-gpu/version/10](https://ml.azure.com/registries/azureml/environments/acft-multimodal-gpu/version/10)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-multimodal-gpu:10

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2004-cu117-py38-torch201:biweekly.202401.3

USER root
RUN apt-get -y update

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Vulnerability fix
RUN pip install datasets==2.15.0
RUN pip install pyarrow==14.0.1
# dummy number to change when needing to force rebuild without changing the definition: 1
```