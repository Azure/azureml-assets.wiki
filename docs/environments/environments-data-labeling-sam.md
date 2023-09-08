# data-labeling-sam

## Overview 

**Description**: GPU based environment for AML Data Labeling SAM Embedding Generation.

**Version**: 2

### Tags 

`OS : Ubuntu20.04`  `Python : 3.9`  `GPU : Cuda11` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/data-labeling-sam/version/2](https://ml.azure.com/registries/azureml/environments/data-labeling-sam/version/2)

**Docker image**: mcr.microsoft.com/azureml/curated/data-labeling-sam:2

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230907.v1

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/data-labeling-sam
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

# support Deepspeed launcher requirement of passwordless ssh login
RUN apt-get update
RUN apt-get install -y openssh-server openssh-client
```

### conda_dependencies.yaml

```yaml
name: data-labeling-sam
channels:
- conda-forge
- pytorch
dependencies:
- python=3.8.13
- pip=21.3.1
- pip:
  - azureml-core==1.53.0
  - azureml-contrib-dataset==1.53.0
  - azureml-dataset-runtime[fuse,pandas]
  - azureml-defaults==1.53.0
  - azure-ml-component==0.9.18.post2
  - azureml-mlflow==1.53.0
  - azureml-contrib-services==1.53.0
  - torch-tb-profiler~=0.4.0
  - azureml-automl-common-tools==1.53.0
  - azureml-inference-server-http~=0.8.0
  - inference-schema~=1.5.0
  - regex
  - opencv-python-headless
  - pycocotools
  - Pillow
  - torch
  - torchvision
  - git+https://github.com/facebookresearch/segment-anything.git

```