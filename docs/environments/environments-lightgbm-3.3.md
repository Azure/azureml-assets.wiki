# lightgbm-3.3

## Overview 

**Description**: An environment for tasks such as regression, clustering, and classification with LightGBM. Contains the Azure ML SDK and additional python packages.

**Version**: 11

### Tags 

`LightGBM : 3.3`  `OS : Ubuntu20.04`  `Training`  `Preview`  `OpenMpi : 4.1.0`  `Python : 3.8` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/lightgbm-3.3/version/11](https://ml.azure.com/registries/azureml/environments/lightgbm-3.3/version/11)

**Docker image**: mcr.microsoft.com/azureml/curated/lightgbm-3.3:11

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230907.v1

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/lightgbm-3.3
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
name: lightgbm-3.3
channels:
- anaconda
- conda-forge
dependencies:
- python=3.8
- pip=21.3.1
- pandas>=1.1,<1.2
- scipy~=1.10.0
- numpy~=1.22.0
- pip:
  - wheel~=0.38.1
  - azureml-core==1.53.0
  - azureml-defaults==1.53.0
  - azureml-mlflow==1.53.0
  - azureml-telemetry==1.53.0
  - azureml-automl-common-tools==1.53.0
  - scikit-learn~=0.24.1
  - xgboost~=1.4.0
  - lightgbm~=3.3.5
  - distributed~=2021.10.0
  - adlfs~=0.7.0
  # vulnerabilities
  - cryptography>=41.0.2
  - aiohttp>=3.8.5
  - certifi >= 2023.07.22
  - requests >= 2.31.0
```