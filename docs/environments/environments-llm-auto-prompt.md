# llm-auto-prompt

## Overview 

**Description**: An environment for auto prompt components.

**Version**: 11

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/llm-auto-prompt/version/11](https://ml.azure.com/registries/azureml/environments/llm-auto-prompt/version/11)

**Docker image**: mcr.microsoft.com/azureml/curated/llm-auto-prompt:11

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230907.v1

# Set the shared environment path
ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/auto-prompt

# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

RUN pip install azureml-metrics==0.0.21.post1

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
  - azureml-rag[cognitive_search,data_generation]==0.1.24.2
  - matplotlib>=3.3,<3.4
  - psutil>=5.8,<5.9
  - tqdm>=4.59,<4.60
  - pandas>=1.1,<1.2
  - scipy>=1.10.0
  - numpy>=1.22
  - ipykernel~=6.0
  - azureml-core==1.53.0
  - azureml-telemetry==1.53.0
  - azureml-train-core==1.53.0
  - azureml-mlflow==1.53.0
  - scikit-learn==0.24.1
  - mltable
  - transformers==4.30.0
  - torch~=1.11
  - openai~=0.27.4
  - azure-ai-ml~=1.8.0
  - bert_score
  - seaborn
  - sentence-transformers
  - tenacity==8.2.2
  - cryptography>=41.0.3
  - tornado>=6.3.3
```