# acft-medimageinsight-embedding-generator

## Overview 

Environment used by MedImageInsight Embedding Generation component

**Version**: 22

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-medimageinsight-embedding-generator/version/22](https://ml.azure.com/registries/azureml/environments/acft-medimageinsight-embedding-generator/version/22)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-medimageinsight-embedding-generator:22

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu126-py310-torch280:biweekly.202512.1.v1

USER root
RUN apt-get -y update

# Install unzip
RUN apt-get -y install unzip libc-bin libc-bin libc-dev locales libc6 dpkg-dev dpkg libdpkg-perl libssl-dev libssl3 openssl

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Upgrade requests in the system Python (3.13) for fixing vulnerability
RUN /opt/conda/bin/python3.13 -m pip install --upgrade requests urllib3 || true

```