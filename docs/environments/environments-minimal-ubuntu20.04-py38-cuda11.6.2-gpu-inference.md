# minimal-ubuntu20.04-py38-cuda11.6.2-gpu-inference

## Overview 

**Description**: AzureML minimal/Ubuntu 20.04/Python 3.8 gpu environment.

**Version**: 16

### Tags 

`OS : Ubuntu20.04`  `Inferencing`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/minimal-ubuntu20.04-py38-cuda11.6.2-gpu-inference/version/16](https://ml.azure.com/registries/azureml/environments/minimal-ubuntu20.04-py38-cuda11.6.2-gpu-inference/version/16)

**Docker image**: mcr.microsoft.com/azureml/curated/minimal-ubuntu20.04-py38-cuda11.6.2-gpu-inference:16

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/inference-base-gpu-2004:20230918.v1

WORKDIR /

ENV AZUREML_CONDA_ENVIRONMENT_PATH=/azureml-envs/minimal
ENV AZUREML_CONDA_DEFAULT_ENVIRONMENT=$AZUREML_CONDA_ENVIRONMENT_PATH
# Prepend path to AzureML conda environment
ENV PATH=$AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

ENV LD_LIBRARY_PATH=$AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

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
  - azureml-inference-server-http==0.8.4.2
  # vulnerabilities
  - cryptography>=41.0.3
  - requests>=2.31.0
  - certifi>=2023.07.22
  - wheel>=0.38.1
```