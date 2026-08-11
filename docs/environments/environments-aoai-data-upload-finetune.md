# aoai-data-upload-finetune

## Overview 

Environment used by proxy AOAI components

**Version**: 52

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/52](https://ml.azure.com/registries/azureml/environments/aoai-data-upload-finetune/version/52)

**Docker image**: mcr.microsoft.com/azureml/curated/aoai-data-upload-finetune:52

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20260810.v1

# Upgrade base-image OS packages that are still vulnerable in the rendered base image.
RUN apt-get update \
    && apt-get install -y --only-upgrade --no-install-recommends \
        tar \
        libsqlite3-0 \
        rsyslog \
        libpam-runtime \
        libpam0g \
        libpam-modules \
        libpam-modules-bin \
        nginx-common \
        nginx-light \
        nginx \
        wget \
        libkrb5support0 \
        libgssapi-krb5-2 \
        libk5crypto3 \
        libkrb5-3 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install -r requirements.txt --no-cache-dir

```