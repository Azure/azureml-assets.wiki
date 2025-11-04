# acpt-automl-image-framework-selector-gpu

## Overview 

Environment used by framework selector component for automl image workloads

**Version**: 65

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acpt-automl-image-framework-selector-gpu/version/65](https://ml.azure.com/registries/azureml/environments/acpt-automl-image-framework-selector-gpu/version/65)

**Docker image**: mcr.microsoft.com/azureml/curated/acpt-automl-image-framework-selector-gpu:65

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu118-py310-torch271:biweekly.202509.2

RUN apt-get -y update && apt-get install -y expat libxml2 libc-bin libc-bin libc-dev locales libc6 dpkg-dev dpkg libdpkg-perl libssl-dev libssl3 openssl


# Install required packages
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Flag needed to enable control flow which is in PrP.
ENV AZURE_ML_CLI_PRIVATE_FEATURES_ENABLED=True

# Vulnerability Fix
RUN pip install gunicorn==23.0.0
RUN pip install certifi==2024.07.04
RUN pip install onnx==1.17.0

# Upgrade requests in the system Python (3.13) for fixing vulnerability
RUN /opt/conda/bin/python3.13 -m pip install --upgrade requests urllib3 || true

```