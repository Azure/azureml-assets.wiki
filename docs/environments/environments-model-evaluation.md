# model-evaluation

## Overview 

**Description**: Environment for evaluating mlflow models.

**Version**: 12

### Tags 

`OS : Ubuntu20.04`  `Evaluation`  `MLFlow : 2.2.1`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/model-evaluation/version/12](https://ml.azure.com/registries/azureml/environments/model-evaluation/version/12)

**Docker image**: mcr.microsoft.com/azureml/curated/model-evaluation:12

## Docker build context

### Dockerfile

```dockerfile
# PTCA Image (enabling Singularity Support)
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch200:biweekly.202309.1
#FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230822.v1

RUN apt-get update && apt-get -y upgrade

WORKDIR /
ENV CONDA_PREFIX=/azureml-envs/model-evaluation
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX

COPY conda.yaml .
# Create conda environment
RUN conda env create -p $CONDA_PREFIX -f conda.yaml -q && \
    rm conda.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y

# Prepend path to AzureML conda environment
ENV PATH=$CONDA_PREFIX/bin:$PATH

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH $CONDA_PREFIX/lib:$LD_LIBRARY_PATH

# not able to install packages with extra requires in conda.yaml
RUN pip install azureml-acft-common-components["image"]>=0.0.9

```

### conda.yaml

```yaml
name: model-evaluation
channels:
- conda-forge
- anaconda
- pytorch
- nvidia
dependencies:
- python=3.8
- pip=21.2.4
- pytorch=1.13.1
- pytorch-cuda=11.7
- pip:
  - matplotlib>=3.3,<3.4
  - protobuf<4.0.0
  - psutil>=5.8,<5.9
  - pandas>=1.1,<1.2
  - azureml-core==1.53.0
  - azureml-defaults==1.53.0
  - azureml-mlflow==1.53.0
  - azureml-telemetry==1.53.0
  - azureml-evaluate-mlflow==0.0.25
  - azureml-metrics==0.0.25.post1
  - xgboost==1.6.1
  - statsmodels==0.11.0
  - lightgbm==3.2.1
  - msrest==0.6.21
  - mltable==1.5.0
  - cryptography==41.0.2
  - aiohttp==3.8.5
  - certifi==2023.07.22
```