# designer-recommender

## Overview 

AzureML Designer Recommender image

**Version**: 101

### Tags 

`Python : 3.8.10`  `OS : Ubuntu22.04` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/designer-recommender/version/101](https://ml.azure.com/registries/azureml/environments/designer-recommender/version/101)

**Docker image**: mcr.microsoft.com/azureml/curated/designer-recommender:101

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04:20250527.v1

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


```