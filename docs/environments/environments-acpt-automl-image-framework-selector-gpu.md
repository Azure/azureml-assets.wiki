# acpt-automl-image-framework-selector-gpu

## Overview 

**Description**: Environment used by framework selector component for automl image workloads

**Version**: 3

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acpt-automl-image-framework-selector-gpu/version/3](https://ml.azure.com/registries/azureml/environments/acpt-automl-image-framework-selector-gpu/version/3)

**Docker image**: mcr.microsoft.com/azureml/curated/acpt-automl-image-framework-selector-gpu:3

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/vision/stable-ubuntu2004-cu117-py38-torch1131:biweekly.202309.1.v1

RUN apt-get -y update

# Install required packages
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Flag needed to enable control flow which is in PrP.
ENV AZURE_ML_CLI_PRIVATE_FEATURES_ENABLED=True

```

### requirements.txt

```txt
azureml-acft-common-components==0.0.29
azure-ai-ml==1.9.0
mldesigner
mlflow
azureml-mlflow
azureml-core
requests
certifi==2023.07.22
cryptography==41.0.3
setuptools==67.6.0
```