# python-sdk-v2

## Overview 

**Description**: Environment containing Azure SDK for Python v2

**Version**: 8

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/8](https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/8)

**Docker image**: mcr.microsoft.com/azureml/curated/python-sdk-v2:8

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230907.v1

RUN apt-get update -y && apt-get install openssh-server openssh-client curl -y

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/python-sdk-v2
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX
ENV PATH=$CONDA_PREFIX/bin:$PATH

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $CONDA_PREFIX -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y

```

### conda_dependencies.yaml

```yaml
name: python-sdk-v2
channels:
  - conda-forge
dependencies:
  - python=3.8
  - pip=21.2.4
  - pip:
    - azure-ai-ml==1.10.0
    - azure-identity==1.14.0
    # v1 package for fetching run details
    - azureml-core==1.53.0
    # v1 package for logging and telemetry. Switch to using application-insights and implementing custom logging
    - azureml-telemetry==1.53.0
    - cryptography==41.0.3
    - certifi==2023.7.22

```