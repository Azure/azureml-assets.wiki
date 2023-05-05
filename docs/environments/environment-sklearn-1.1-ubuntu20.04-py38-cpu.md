## sklearn-1.1-ubuntu20.04-py38-cpu

### README file 

### Overview 

**Description**: An environment for tasks such as regression, clustering, and classification with Scikit-learn. Contains the Azure ML SDK and additional python packages.

**Version**: 17

**Try it**: [https://ml.azure.com/registries/azureml/environments/sklearn-1.1-ubuntu20.04-py38-cpu/version/17](https://ml.azure.com/registries/azureml/environments/sklearn-1.1-ubuntu20.04-py38-cpu/version/17)

## Image

### mcr.microsoft.com/azureml/curated/sklearn-1.1-ubuntu20.04-py38-cpu:17

## Docker context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:5d24ccb3c12cd77f7c9ab1f8d748500964519d984d7b22648055f331d442cbad

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/sklearn-1.1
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
name: sklearn-1.1
channels:
- anaconda
- conda-forge
dependencies:
- python=3.8
- pip=21.3.1
- pandas~=1.3.0
- scipy~=1.7.0
- numpy~=1.21.0
- pip:
  - matplotlib~=3.5.0
  - psutil~=5.8.0
  - tqdm~=4.62.0
  - ipykernel~=6.0
  - azureml-core==1.48.0
  - azureml-defaults==1.48.0
  - azureml-mlflow==1.48.0
  - azureml-telemetry==1.48.0
  - scikit-learn~=1.1.0
  - debugpy~=1.6.3

```

### Asset Tags 

- OS : Ubuntu20.04
- Preview
- Scikit-learn : 1.1
- Training