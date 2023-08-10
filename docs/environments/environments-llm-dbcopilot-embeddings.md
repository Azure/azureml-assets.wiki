# llm-dbcopilot-embeddings

## Overview 

**Description**: An environment for Large Language Model Retrieval Augmented Generation standard grounding database components.

**Version**: 6

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/llm-dbcopilot-embeddings/version/6](https://ml.azure.com/registries/azureml/environments/llm-dbcopilot-embeddings/version/6)

**Docker image**: mcr.microsoft.com/azureml/curated/llm-dbcopilot-embeddings:6

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230808.v1

ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/dbcopilot
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

USER root

# ODBC
# adding custom MS repository
RUN curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add -
RUN curl https://packages.microsoft.com/config/debian/11/prod.list > /etc/apt/sources.list.d/mssql-release.list

# install SQL Server drivers
# install SQL Server tools
RUN apt-get update && ACCEPT_EULA=Y apt-get install -y msodbcsql18 mssql-tools18
RUN echo 'export PATH="$PATH:/opt/mssql-tools18/bin"' >> ~/.bashrc
RUN /bin/bash -c "source ~/.bashrc"


# Workaround: install packages with extra index url. Will be removed after the packages are published to pypi
RUN pip install https://ragsample.blob.core.windows.net/ragdata/wheels/dbcopilot/dbcopilot-0.3.20230613.dev4-py3-none-any.whl
RUN pip install https://ragsample.blob.core.windows.net/ragdata/wheels/dbcopilot/db_copilot_tool-0.1.3-py3-none-any.whl

```

### conda_dependencies.yaml

```yaml
name: llm-dbcopilot-embeddings
channels:
  - conda-forge
  - anaconda
dependencies:
  - python=3.8
  - pip=21.3.1
  - pip:
      - azureml-rag[cognitive_search,data_generation]>=0.1.16
      - langchain==0.0.220
      - azureml-contrib-services
      - azure-identity==1.12.0
      - azureml-core==1.52.0
      - azure-ai-ml~=1.4.0
      - cryptography~=41.0.1

```