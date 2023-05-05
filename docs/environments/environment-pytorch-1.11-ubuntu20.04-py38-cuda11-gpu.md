## pytorch-1.11-ubuntu20.04-py38-cuda11-gpu

## Overview 

**Description**: DEPRECATED: Please use pytorch-1.11-cuda11.5 instead.

**Version**: 18

### Tags 

`PyTorch : 1.11`  `GPU : Cuda11`  `OS : Ubuntu20.04`  `Training`  `Preview`  `Deprecated`  `DeleteOn : 2023-03-20` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/pytorch-1.11-ubuntu20.04-py38-cuda11-gpu/version/18](https://ml.azure.com/registries/azureml/environments/pytorch-1.11-ubuntu20.04-py38-cuda11-gpu/version/18)

**Docker image**: mcr.microsoft.com/azureml/curated/pytorch-1.11-ubuntu20.04-py38-cuda11-gpu:18

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-cuda11.3-cudnn8-ubuntu20.04@sha256:84eb72cc798b4ae61726f645c1b8a6ebab8d21f9ee46a14076b8aaf7b2136da0

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/pytorch-1.11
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
name: pytorch-1.11
channels:
- anaconda
- pytorch
- conda-forge
dependencies:
- python=3.8
- pip=20.2.4
- pytorch=1.11.0
- torchvision=0.12.0
- torchaudio=0.11.0
- cudatoolkit=11.3
- nvidia-apex=0.1.0
- gxx_linux-64
- pip:
  - matplotlib>=3.3,<3.4
  - psutil>=5.8,<5.9
  - tqdm>=4.59,<4.63
  - pandas>=1.3,<1.4
  - scipy>=1.5,<1.8
  - numpy>=1.10,<1.22
  - ipykernel~=6.0
  - azure-core<1.23.0
  - azureml-defaults==1.50.0
  - azureml-mlflow==1.50.0
  - azureml-telemetry==1.50.0
  - tensorboard==2.6.0
  - tensorflow-gpu==2.6.0
  - onnxruntime-gpu>=1.7,<1.10
  - future==0.18.2
  - torch-tb-profiler==0.3.1
  - msrest==0.6.21
  - debugpy~=1.6.3

```