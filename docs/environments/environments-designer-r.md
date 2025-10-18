# designer-r

## Overview 

AzureML Designer R image

**Version**: 111

### Tags 

`Python : 3.12.8`  `OS : Ubuntu22.04` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/designer-r/version/111](https://ml.azure.com/registries/azureml/environments/designer-r/version/111)

**Docker image**: mcr.microsoft.com/azureml/curated/designer-r:111

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04:20251002.v1

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/designer-r
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX
ENV PATH=$CONDA_PREFIX/bin:$PATH

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH

USER root

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $CONDA_PREFIX -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y 

RUN rm -rf /opt/miniconda/pkgs/


```