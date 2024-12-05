# acpt-automl-image-framework-selector-gpu

## Overview 

Environment used by framework selector component for automl image workloads

**Version**: 45

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acpt-automl-image-framework-selector-gpu/version/45](https://ml.azure.com/registries/azureml/environments/acpt-automl-image-framework-selector-gpu/version/45)

**Docker image**: mcr.microsoft.com/azureml/curated/acpt-automl-image-framework-selector-gpu:45

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2004-cu118-py310-torch222:biweekly.202412.1

RUN apt-get -y update

# Install required packages
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Flag needed to enable control flow which is in PrP.
ENV AZURE_ML_CLI_PRIVATE_FEATURES_ENABLED=True

# Vulnerability Fix
RUN pip install gunicorn==22.0.0
RUN pip install certifi==2024.07.04
RUN pip install onnx==1.17.0
# dummy number to change when needing to force rebuild without changing the definition: 1
```