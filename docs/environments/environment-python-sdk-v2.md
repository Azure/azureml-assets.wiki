# python-sdk-v2

## Overview 

**Description**: Environment containing Azure SDK for Python v2.

**Version**: 3

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/3](https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/3)

**Docker image**: mcr.microsoft.com/azureml/curated/python-sdk-v2:3

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:21a5aff01e75574d94cd25802026a9ac5be1936dc2afe2973537f2c47abd4bc5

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
    - azure-ai-ml==1.7.1
    - azure-identity==1.13.0
    - azureml-core==1.50.0

```