# responsibleai-text-ubuntu20.04-py38-cpu

## Overview 

**Description**: AzureML Responsible AI Text environment.

**Version**: 31

### Tags 

`OS : Ubuntu20.04`  `Training`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/responsibleai-text-ubuntu20.04-py38-cpu/version/31](https://ml.azure.com/registries/azureml/environments/responsibleai-text-ubuntu20.04-py38-cpu/version/31)

**Docker image**: mcr.microsoft.com/azureml/curated/responsibleai-text-ubuntu20.04-py38-cpu:31

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20231002.v1

ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/responsibleai-text

# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

RUN pip install --pre 'azure-ai-ml' 'azure-storage-blob<=12.13.0' 'numpy<1.24.0'

# Install main azureml packages
RUN pip install 'azureml-core==1.53.0' \
                'azureml-mlflow==1.53.0' \
                'azureml-rai-utils==0.0.6'

RUN pip install 'azureml-dataset-runtime==1.53.0' \
                'azureml-telemetry==1.53.0' \
                'Werkzeug==2.2.3'

# Install huggingface evaluate package from source
# see issue https://github.com/huggingface/datasets/issues/6182
RUN pip install git+https://github.com/huggingface/evaluate.git

RUN pip freeze

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH $AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

```

### conda_dependencies.yaml

```yaml
name: responsibleai-text
channels:
  - conda-forge
  - defaults
  - huggingface
  - anaconda
  - pytorch
dependencies:
  - python=3.8
  - pip
  - pytorch
  - captum
  - cpuonly
  - pycocotools==2.0.4
  - pip:
    - numpy==1.22.0
    - responsibleai~=0.30.0
    - raiwidgets~=0.30.0
    - pyarrow
    - azure-core==1.25.1
    - mlflow
    - markupsafe<2.1.0
    - itsdangerous==2.0.1
    - responsibleai-text[qa]==0.2.1
    - click<8.0.0
    - mltable==1.4.1
    - transformers>=4.17.0
    - ml-wrappers~=0.5.2
    - nlp-feature-extractors==0.1.0
    - datasets
    - typing-extensions<4.6.1

```