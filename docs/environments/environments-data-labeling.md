# data-labeling

## Overview 

**Description**: CPU based environment for AML Data Labeling.

**Version**: 10

### Tags 

`OS : Ubuntu20.04`  `Python : 3.9` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/data-labeling/version/10](https://ml.azure.com/registries/azureml/environments/data-labeling/version/10)

**Docker image**: mcr.microsoft.com/azureml/curated/data-labeling:10

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230907.v1

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/data-labeling
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX
ENV PATH=$CONDA_PREFIX/bin:$PATH

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH

RUN apt-get update && apt-get install -y --no-install-recommends \
    libcairo2-dev \
    pkg-config \
    python3-dev && \
    apt-get clean -y && \
    rm -rf /var/lib/apt/lists/* && \
    rm -rf /usr/share/man/*

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $CONDA_PREFIX -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y

```

### conda_dependencies.yaml

```yaml
name: data-labeling
channels:
- conda-forge
- pytorch
dependencies:
- python=3.9
- pip=21.3.1
- pip:
  - azureml-core==1.53.0
  - azureml-contrib-dataset==1.53.0
  - azureml-dataset-runtime[fuse,pandas]
  - azureml-defaults==1.53.0
  - azure-storage-blob==12.14.1
  - Pillow==10.0.1
  - pycairo==1.20.1
  - pydicom==2.4.3
  - python-rle==0.0.3
  

```