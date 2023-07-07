# python-sdk-v2

## Overview 

**Description**: Environment containing Azure SDK for Python v2.

**Version**: 6

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/6](https://ml.azure.com/registries/azureml/environments/python-sdk-v2/version/6)

**Docker image**: mcr.microsoft.com/azureml/curated/python-sdk-v2:6

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230628.v1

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
    - azure-ai-ml==1.8.0
    - azure-identity==1.13.0
    # v1 package for fetching run details
    - azureml-core==1.52.0
    # v1 package for logging and telemetry. Switch to using application-insights and implementing custom logging
    - azureml-telemetry==1.52.0

```