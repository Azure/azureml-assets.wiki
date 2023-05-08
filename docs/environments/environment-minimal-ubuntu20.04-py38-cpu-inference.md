# minimal-ubuntu20.04-py38-cpu-inference

## Overview 

**Description**: AzureML minimal/Ubuntu 20.04/Python 3.8 cpu environment.

**Version**: 10

### Tags 

`OS : Ubuntu20.04`  `Inferencing`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/minimal-ubuntu20.04-py38-cpu-inference/version/10](https://ml.azure.com/registries/azureml/environments/minimal-ubuntu20.04-py38-cpu-inference/version/10)

**Docker image**: mcr.microsoft.com/azureml/curated/minimal-ubuntu20.04-py38-cpu-inference:10

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/inference-base-2004@sha256:289ec5582f1f314c0dcda319fe9598dadf2996ddf4f37d88d71ee8722137321d

WORKDIR /
ENV AZUREML_CONDA_ENVIRONMENT_PATH=/azureml-envs/minimal
ENV AZUREML_CONDA_DEFAULT_ENVIRONMENT=$AZUREML_CONDA_ENVIRONMENT_PATH

# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

ENV LD_LIBRARY_PATH $AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

# Create conda environment
USER root
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y   
USER dockeruser

CMD [ "runsvdir", "/var/runit" ]
```

### conda_dependencies.yaml

```yaml
name: minimal
channels:
- anaconda
- conda-forge
dependencies:
- python=3.8.13
- pip=22.1.2
- pip:
  - azureml-inference-server-http~=0.7.0
  - certifi==2022.12.07
  - setuptools==65.5.1
  - wheel==0.38.1
```