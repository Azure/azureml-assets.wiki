## tensorflow-2.8-ubuntu20.04-py38-cuda11-gpu

### README file 

### Overview 

**Description**: An environment for deep learning with Tensorflow containing the Azure ML SDK and additional python packages.

**Version**: 18

**Try it**: [https://ml.azure.com/registries/azureml/environments/tensorflow-2.8-ubuntu20.04-py38-cuda11-gpu/version/18](https://ml.azure.com/registries/azureml/environments/tensorflow-2.8-ubuntu20.04-py38-cuda11-gpu/version/18)

## Image

### mcr.microsoft.com/azureml/curated/tensorflow-2.8-ubuntu20.04-py38-cuda11-gpu:18

## Docker context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-cuda11.3-cudnn8-ubuntu20.04@sha256:ff94c86cfc63ce805872b5138a788a60c302b2ed9ba2b6f120ef51cece2885c5

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/tensorflow-2.8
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
name: tensorflow-2.8
channels:
- anaconda
- conda-forge
dependencies:
- python=3.8
- pip=20.2.4
- pandas~=1.3.0
- scipy~=1.7.0
- numpy~=1.21.0
- protobuf=3.20
- pip:
  - matplotlib~=3.5.0
  - psutil~=5.8.0
  - tqdm~=4.62.0
  - ipykernel~=6.0
  - azureml-core==1.48.0
  - azureml-defaults==1.48.0
  - azureml-mlflow==1.48.0
  - azureml-telemetry==1.48.0
  - tensorboard~=2.8.0
  - tensorflow-gpu~=2.8.0
  - tensorflow-datasets~=4.5.0
  - debugpy~=1.6.3

```

### Asset Tags 

- GPU : Cuda11
- OS : Ubuntu20.04
- Preview
- Tensorflow : 2.8
- Training