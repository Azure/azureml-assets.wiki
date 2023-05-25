# tensorflow-2.9-cuda11

## Overview 

**Description**: DEPRECATED: Please use tensorflow-2.11-cuda11 or tensorflow-2.12-cuda11 instead. An environment for deep learning with Tensorflow containing the Azure ML SDK and additional python packages.

**Version**: 8

### Tags 

`Tensorflow : 2.9`  `GPU : Cuda11`  `OS : Ubuntu20.04`  `Training`  `Preview`  `Python : 3.8`  `Deprecated` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/tensorflow-2.9-cuda11/version/8](https://ml.azure.com/registries/azureml/environments/tensorflow-2.9-cuda11/version/8)

**Docker image**: mcr.microsoft.com/azureml/curated/tensorflow-2.9-cuda11:8

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-cuda11.3-cudnn8-ubuntu20.04@sha256:d1b12359c0303f1f3426b955d8be0ab9ad9058d71540a3f40c491553db90d758

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/tensorflow-2.9
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX
ENV PATH=$CONDA_PREFIX/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN HOROVOD_WITH_TENSORFLOW=1 conda env create -p $CONDA_PREFIX -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH


```

### conda_dependencies.yaml

```yaml
name: tensorflow-2.9
channels:
- anaconda
- conda-forge
dependencies:
- python=3.8
- pip=21.1
- pandas~=1.3.0
- scipy~=1.7.0
- numpy~=1.22.0
- pip:
  - wheel~=0.38.1
  - matplotlib~=3.5.0
  - psutil~=5.8.0
  - tqdm~=4.62.0
  - ipykernel~=6.20.2
  - azureml-core==1.51.0
  - azureml-defaults==1.51.0
  - azureml-mlflow==1.51.0
  - azureml-telemetry==1.51.0
  - tensorboard~=2.9.0
  - tensorflow-gpu~=2.9.0
  - tensorflow-datasets~=4.5.0
  - onnxruntime-gpu~=1.9.0
  - protobuf~=3.19.0
  - horovod[tensorflow-gpu]
  - debugpy~=1.6.3

```