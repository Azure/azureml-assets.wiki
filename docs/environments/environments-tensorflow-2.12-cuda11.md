# tensorflow-2.12-cuda11

## Overview 

**Description**: An environment for deep learning with Tensorflow containing the Azure ML SDK and additional python packages.

**Version**: 5

### Tags 

`Tensorflow : 2.12`  `GPU : Cuda11`  `OS : Ubuntu20.04`  `Training`  `Preview`  `Python : 3.8` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/tensorflow-2.12-cuda11/version/5](https://ml.azure.com/registries/azureml/environments/tensorflow-2.12-cuda11/version/5)

**Docker image**: mcr.microsoft.com/azureml/curated/tensorflow-2.12-cuda11:5

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-cuda11.8-cudnn8-ubuntu22.04@sha256:dac0bfa3452e0e860b92a6ca453d543857d9faf83da06521b1bebd8a3331d43e

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/tensorflow-2.12-cuda11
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
name: tensorflow-2.12-cuda11
channels:
- conda-forge
- anaconda
dependencies:
- python=3.8
- pip=21.1
- pandas~=1.3.0
- scipy~=1.7.0
- numpy~=1.22.0
- pip:
  - setuptools==65.5.1
  - wheel~=0.38.1
  - matplotlib~=3.5.0
  - psutil~=5.8.0
  - tqdm~=4.62.0
  - ipykernel~=6.20.2
  - azureml-core==1.51.0.post1
  - azureml-defaults==1.51.0
  - azureml-mlflow==1.51.0
  - azureml-telemetry==1.51.0
  - tensorboard~=2.12.0
  - tensorflow~=2.12.0
  - tensorflow-datasets~=4.5.0
  - onnxruntime-gpu~=1.9.0
  - protobuf~=4.22.0
  - horovod[tensorflow]
  - debugpy~=1.6.3

```