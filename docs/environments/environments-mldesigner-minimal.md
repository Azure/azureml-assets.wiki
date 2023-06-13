# mldesigner-minimal

## Overview 

**Description**: CPU based environment for pipelines (ML Designer) minimal version.

**Version**: 7

### Tags 

`OS : Ubuntu20.04`  `Python : 3.8` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/7](https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/7)

**Docker image**: mcr.microsoft.com/azureml/curated/mldesigner-minimal:7

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:60b340c2b7b83db890391136ca43f2f9a7f52c220c9e896b15790d6e43278d03

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/mldesigner-minimal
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
name: mldesigner-minimal
channels:
- conda-forge
dependencies:
- python=3.8.13
- pip=21.3.1
- pip:
  - mldesigner==0.1.0b13
  - cryptography==39.0.1
  - requests==2.31.0

```