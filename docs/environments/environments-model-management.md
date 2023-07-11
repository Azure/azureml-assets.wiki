# model-management

## Overview 

**Description**: Environment used by Model Management components

**Version**: 13

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/model-management/version/13](https://ml.azure.com/registries/azureml/environments/model-management/version/13)

**Docker image**: mcr.microsoft.com/azureml/curated/model-management:13

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu113-py38-torch1110@sha256:61410086d7092f1c17f64ebd95141632a2c0058f5c0ae12fc9103429872c0bf7

WORKDIR /

RUN apt-get update && apt-get install -y git git-lfs

# azcopy install starts
RUN echo "Downloading azcopy to file azcopy.tar ....";\
    wget https://aka.ms/downloadazcopy-v10-linux -O azcopy.tar --no-verbose;\
    tar -xvf azcopy.tar;\
    mkdir -p ./azcopy/bin/;\
    cp ./azcopy_linux_amd64_*/azcopy ./bin/;\
    rm azcopy.tar;\
    rm -rf ./azcopy_linux_amd64_*;\
    which azcopy | grep -o azcopy > /dev/null &&  echo "azcopy not installed" || echo "azcopy installed";

COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# List installed packages
RUN pip list

## Delete
RUN rm requirements.txt

```

### requirements.txt

```txt
azure-core==1.28.0
azure-ai-ml==1.8.0
azure-identity==1.13.0
azureml-evaluate-mlflow==0.0.18.post1
ffmpeg-python==0.2.0
langcodes==3.3.0
sentencepiece==0.1.99
accelerate==0.20.3
wget==3.2
applicationinsights==0.11.10
azureml-automl-core==1.52.0.post1
azureml-telemetry==1.52.0

```