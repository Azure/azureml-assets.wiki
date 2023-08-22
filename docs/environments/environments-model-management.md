# model-management

## Overview 

**Description**: Environment used by Model Management components

**Version**: 14

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/model-management/version/14](https://ml.azure.com/registries/azureml/environments/model-management/version/14)

**Docker image**: mcr.microsoft.com/azureml/curated/model-management:14

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu113-py38-torch1110@sha256:5810657bea323c5b9f5d2216649c9d5b137069b4235c674708f61b147c11f521

WORKDIR /

RUN apt-get update && apt-get -y upgrade && apt-get install openssh-server openssh-client curl graphviz -y git git-lfs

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
azure-core==1.29.2
azure-ai-ml==1.9.0
azure-identity==1.14.0
azureml-evaluate-mlflow==0.0.24
ffmpeg-python==0.2.0
langcodes==3.3.0
sentencepiece==0.1.99
accelerate==0.21.0
wget==3.2
applicationinsights==0.11.10
azureml-automl-core==1.52.0.post1
azureml-telemetry==1.52.0
cryptography==41.0.3
scipy==1.10.0
aiohttp==3.8.5
certifi==2023.07.22

```