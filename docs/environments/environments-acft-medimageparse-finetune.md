# acft-medimageparse-finetune

## Overview 

AzureML ACFT MedImageParse Image for Training

**Version**: 3

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-medimageparse-finetune/version/3](https://ml.azure.com/registries/azureml/environments/acft-medimageparse-finetune/version/3)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-medimageparse-finetune:3

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu126-py310-torch280:biweekly.202509.2

USER root
RUN apt-get -y update && apt-get install -y libc-bin libc-bin libc-dev locales libc6 dpkg-dev dpkg libdpkg-perl libssl-dev libssl3 openssl


COPY requirements.txt .

RUN pip install -r requirements.txt
```