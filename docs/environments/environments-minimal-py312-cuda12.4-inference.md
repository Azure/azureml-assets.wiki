# minimal-py312-cuda12.4-inference

## Overview 

AzureML minimal/Python 3.12 cuda12.4 environment.

**Version**: 5

### Tags 

`OS : Ubuntu22.04`  `Inferencing`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/minimal-py312-cuda12.4-inference/version/5](https://ml.azure.com/registries/azureml/environments/minimal-py312-cuda12.4-inference/version/5)

**Docker image**: mcr.microsoft.com/azureml/curated/minimal-py312-cuda12.4-inference:5

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/inference-base-cuda12.4-ubuntu22.04@sha256:b6df6d2fb7358c57c7005834a313028aa3bff38a4b8f885e390be7c40af24c20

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