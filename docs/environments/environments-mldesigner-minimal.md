# mldesigner-minimal

## Overview 

CPU based environment for pipelines (ML Designer) minimal version.

**Version**: 65

### Tags 

`OS : Ubuntu22.04`  `Python : 3.1` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/65](https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/65)

**Docker image**: mcr.microsoft.com/azureml/curated/mldesigner-minimal:65

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04:20261221.v1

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

RUN find /opt/miniconda $CONDA_PREFIX -path '*/pip/_vendor/bom.cdx.json' -delete

```