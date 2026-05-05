# acft-medimageparse-finetune

## Overview 

AzureML ACFT MedImageParse Image for Training

**Version**: 12

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-medimageparse-finetune/version/12](https://ml.azure.com/registries/azureml/environments/acft-medimageparse-finetune/version/12)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-medimageparse-finetune:12

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu126-py310-torch280:biweekly.202605.1

USER root

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get -y upgrade && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install -r requirements.txt
RUN pip install --no-build-isolation git+https://github.com/facebookresearch/detectron2.git@a1ce2f9
```