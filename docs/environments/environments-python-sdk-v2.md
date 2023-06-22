# python-sdk-v2

## Overview 

**Description**: Environment containing Azure SDK for Python v2.

**Version**: 4

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/4](https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/4)

**Docker image**: mcr.microsoft.com/azureml/curated/python-sdk-v2:4

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:d87e60a40761fd1bb9efa97d94a9ec52b62a9e7081fd2acd5c7d94ba2852d60a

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
    - azure-core==1.27.1
    - azure-ai-ml==1.8.0
    - azure-identity==1.13.0
    - azureml-core==1.51.0.post1

```