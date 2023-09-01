# acft-transformers-image-gpu

## Overview 

**Description**: Environment used by HuggingFace Transformers Image Finetune components

**Version**: 2

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/2](https://ml.azure.com/registries/azureml/environments/acft-transformers-image-gpu/version/2)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-transformers-image-gpu:2

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/vision/stable-ubuntu2004-cu117-py38-torch1131:biweekly.202308.1

USER root
RUN apt-get -y update

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

```

### requirements.txt

```txt
azureml-metrics==0.0.25.post1
azureml-evaluate-mlflow==0.0.25
azureml-acft-accelerator==0.0.25
azureml-acft-common-components[image]==0.0.24
azureml-acft-image-components==0.0.25
azureml-core==1.52.0
azure-ai-ml==1.5.0
requests
datasets==2.12.0
transformers==4.29.1
optimum==1.6.4
accelerate==0.19.0
diffusers==0.17.1
numpy==1.22.2
certifi==2023.07.22
cryptography==41.0.3
setuptools==67.6.0
```