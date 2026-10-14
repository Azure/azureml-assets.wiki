# designer-recommender

## Overview 

AzureML Designer Recommender image

**Version**: 114

### Tags 

`Python : 3.12.8`  `OS : Ubuntu24.04` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/designer-recommender/version/114](https://ml.azure.com/registries/azureml/environments/designer-recommender/version/114)

**Docker image**: mcr.microsoft.com/azureml/curated/designer-recommender:114

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20261007.v1

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/designer-recommender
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