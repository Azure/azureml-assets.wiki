# designer-transform

## Overview 

AzureML Designer Transform image

**Version**: 106

### Tags 

`Python : 3.12.8`  `OS : Ubuntu22.04` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/designer-transform/version/106](https://ml.azure.com/registries/azureml/environments/designer-transform/version/106)

**Docker image**: mcr.microsoft.com/azureml/curated/designer-transform:106

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04:20251104.v1

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/designer-transform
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