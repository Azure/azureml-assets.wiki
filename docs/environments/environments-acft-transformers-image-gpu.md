# acft-transformers-image-gpu

## Overview 

Environment used by HuggingFace Transformers Image Finetune components

**Version**: 73

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/73](https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/73)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-transformers-image-gpu:73

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu126-py310-torch280:biweekly.202512.2

USER root
RUN apt-get -y update && apt-get install -y expat libc-bin libc-bin libc-dev locales libc6 dpkg-dev dpkg libdpkg-perl libssl-dev libssl3 openssl

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# vulnerability in base conda env
RUN conda run -n base python -m pip install --upgrade urllib3>=2.6.0

```