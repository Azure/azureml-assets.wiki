# mldesigner-minimal

## Overview 

**Description**: CPU based environment for pipelines (ML Designer) minimal version.

**Version**: 11

### Tags 

`OS : Ubuntu20.04`  `Python : 3.8` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/11](https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/11)

**Docker image**: mcr.microsoft.com/azureml/curated/mldesigner-minimal:11

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230808.v1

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
  - mldesigner==0.1.0b14

```