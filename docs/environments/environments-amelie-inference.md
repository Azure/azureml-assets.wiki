# amelie-inference

## Overview 

(Private Preview) An environment used by Azure Amelie Agent for inferencing the models. This environment is part of a preview feature, and subject to the supplemental terms of use for Microsoft Azure Previews (https://azure.microsoft.com/en-us/support/legal/preview-supplemental-terms/).

**Version**: 2

### Tags 

`Preview`  `Python : 3.11`  `Training` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/amelie-inference/version/2](https://ml.azure.com/registries/azureml/environments/amelie-inference/version/2)

**Docker image**: mcr.microsoft.com/azureml/curated/amelie-inference:2

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/inference-base-2204:20251005.v1

WORKDIR /
ENV AZUREML_CONDA_ENVIRONMENT_PATH=/azureml-envs/minimal
ENV AZUREML_CONDA_DEFAULT_ENVIRONMENT=$AZUREML_CONDA_ENVIRONMENT_PATH

# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

ENV LD_LIBRARY_PATH $AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

# Create conda environment
USER root
RUN sed -i '66,148d' /var/runit/gunicorn/run
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y   
USER dockeruser

CMD [ "runsvdir", "/var/runit" ]

```