## model-management

### README file 

### Overview 

**Description**: Environment used by Model Management components

**Version**: 7

**Try it**: [https://ml.azure.com/registries/azureml/environments/model-management/version/7](https://ml.azure.com/registries/azureml/environments/model-management/version/7)

## Image

### mcr.microsoft.com/azureml/curated/model-management:7

## Docker context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu113-py38-torch1110@sha256:cc6ffe0a8887e054fb795c2ffdf29d4cbc29b269adc499a56779595f88f0ca39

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
azure-core==1.26.4
azure-ai-ml==1.5.0
azure-identity==1.12.0
azureml-evaluate-mlflow==0.0.6.post1
ffmpeg-python==0.2.0
langcodes==3.3.0
sentencepiece==0.1.97
wget==3.2
```

### Asset Tags 

- Preview