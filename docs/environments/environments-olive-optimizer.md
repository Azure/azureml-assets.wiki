# olive-optimizer

## Overview 

**Description**: An environment for olive_optimizer cpu components.

**Version**: 3

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/olive-optimizer/version/3](https://ml.azure.com/registries/azureml/environments/olive-optimizer/version/3)

**Docker image**: mcr.microsoft.com/azureml/curated/olive-optimizer:3

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230907.v1

ENV DEBIAN_FRONTEND=noninteractive
ENV ACCEPT_EULA=Y

RUN apt-get -y update && apt-get -y upgrade && apt-get install -y libsm6 libxext6

# Build python3.9 as the default python
RUN apt-get install -y --no-install-recommends \
        software-properties-common gnupg\
    && add-apt-repository -y ppa:deadsnakes \
    && apt-get install -y --no-install-recommends \
        python3.9-venv \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* && \
    python3.9 -m venv /venv

ENV PATH=/venv/bin:$PATH

RUN pip install --upgrade pip && pip install --upgrade setuptools
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir
```

### requirements.txt

```txt
olive-ai==0.2.1
onnxruntime==1.15.0
pydantic==1.10.10
azureml.core==1.53.0
pandas==2.1.0
plotly==5.16.1
psutil==5.9.5
datasets==2.14.5
transformers==4.33.1
```