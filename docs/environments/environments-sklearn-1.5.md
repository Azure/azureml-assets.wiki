# sklearn-1.5

## Overview 

An environment for tasks such as regression, clustering, and classification with Scikit-learn. Contains the Azure ML SDK and additional python packages.

**Version**: 40

### Tags 

`Scikit-learn : 1.5`  `OS : Ubuntu20.04`  `Training`  `Preview`  `OpenMpi : 4.1.0`  `Python : 3.10` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/sklearn-1.5/version/40](https://ml.azure.com/registries/azureml/environments/sklearn-1.5/version/40)

**Docker image**: mcr.microsoft.com/azureml/curated/sklearn-1.5:40

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20260303.v5

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/sklearn-1.5
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX
ENV PATH=$CONDA_PREFIX/bin:$PATH

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH

# Update package lists and reinstall system OpenSSL & OpenSSH
RUN apt-get update && \
    apt-get install --reinstall -y openssl libssl-dev openssh-server libpam-runtime libc-bin dpkg-dev && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $CONDA_PREFIX -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y

# Security vulnerability fixes
# cryptography: azureml-mlflow==1.62.0 (latest) caps cryptography<46.0.0, so parent upgrade cannot pull in >=46.0.5
RUN conda run -p $CONDA_PREFIX pip install --upgrade urllib3==2.6.3 aiohttp==3.13.3 PyNaCl==1.6.2 cryptography==46.0.5

```