# python-sdk-v2

## Overview 

**Description**: Environment containing Azure SDK for Python v2.

**Version**: 4

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/4](https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/4)

**Docker image**: mcr.microsoft.com/azureml/curated/python-sdk-v2:4

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:34cf59d95d14e145329e112f100b8a7748973d6a9b978f0f75920bd415bbaca6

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
    - azure-core==1.26.4
    - azure-ai-ml==1.7.2
    - azure-identity==1.13.0
    - azureml-core==1.51.0

```