# llm-auto-prompt

## Overview 

**Description**: An environment for auto prompt components.

**Version**: 1

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/llm-auto-prompt/version/1](https://ml.azure.com/registries/azureml/environments/llm-auto-prompt/version/1)

**Docker image**: mcr.microsoft.com/azureml/curated/llm-auto-prompt:1

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230628.v1

ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/auto-prompt

# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

RUN pip install azureml-metrics==0.0.14.post1

# Ideally we wouldn't use a private package - need to move this to pypi
ENV LD_LIBRARY_PATH $AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

```

### conda_dependencies.yaml

```yaml
name: llm-auto-prompt
channels:
- conda-forge
dependencies:
- python=3.8
- pip=21.2.4
- pip:
  - azureml-rag[cognitive_search,data_generation]==0.1.9
  - matplotlib>=3.3,<3.4
  - psutil>=5.8,<5.9
  - tqdm>=4.59,<4.60
  - pandas>=1.1,<1.2
  - scipy>=1.5,<1.6
  - numpy>=1.10,<1.20
  - ipykernel~=6.0
  - azureml-core==1.52.0
  - azureml-telemetry==1.52.0
  - azureml-train-core==1.52.0
  - azureml-mlflow==1.52.0
  - scikit-learn==0.24.1
  - mltable
  - transformers==4.21.1
  - torch==1.11
  - openai
  - azure-ai-ml
  - bert_score
  - seaborn
  - sentence-transformers
  - tenacity==8.2.2

```