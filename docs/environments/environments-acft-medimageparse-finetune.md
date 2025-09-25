# acft-medimageparse-finetune

## Overview 

AzureML ACFT MedImageParse Image for Training

**Version**: 1

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-medimageparse-finetune/version/1](https://ml.azure.com/registries/azureml/environments/acft-medimageparse-finetune/version/1)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-medimageparse-finetune:1

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu126-py310-torch28x:biweekly.202509.2

USER root
RUN apt-get -y update

COPY requirements.txt .

RUN pip install -r requirements.txt
```