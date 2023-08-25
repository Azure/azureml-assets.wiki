# sklearn-1.1

## Overview 

**Description**: An environment for tasks such as regression, clustering, and classification with Scikit-learn. Contains the Azure ML SDK and additional python packages.

**Version**: 12

### Tags 

`Scikit-learn : 1.1`  `OS : Ubuntu20.04`  `Training`  `Preview`  `OpenMpi : 4.1.0`  `Python : 3.8` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/sklearn-1.1/version/12](https://ml.azure.com/registries/azureml/environments/sklearn-1.1/version/12)

**Docker image**: mcr.microsoft.com/azureml/curated/sklearn-1.1:12

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230822.v1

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
- scipy~=1.10.0
- numpy~=1.22.0
- pip:
  - scikit-learn-intelex==2023.2.1
  - wheel~=0.38.1
  - azureml-core==1.53.0
  - azureml-defaults==1.53.0
  - azureml-mlflow==1.53.0
  - azureml-telemetry==1.53.0
  - azureml-automl-common-tools==1.53.0
  - scikit-learn~=1.1.0
  - joblib~=1.2.0
  # vulnerabilities
  - cryptography>=41.0.3
  - certifi >= 2023.07.22
  - requests >= 2.31.0

```