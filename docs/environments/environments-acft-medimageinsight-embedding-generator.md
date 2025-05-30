# acft-medimageinsight-embedding-generator

## Overview 

Environment used by MedImageInsight Embedding Generation component

**Version**: 7

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-medimageinsight-embedding-generator/version/7](https://ml.azure.com/registries/azureml/environments/acft-medimageinsight-embedding-generator/version/7)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-medimageinsight-embedding-generator:7

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu118-py310-torch260:biweekly.202505.2.v1

USER root
RUN apt-get -y update

# Install unzip
RUN apt-get -y install unzip

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir
```