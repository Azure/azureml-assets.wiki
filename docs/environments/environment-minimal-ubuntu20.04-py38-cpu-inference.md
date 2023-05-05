## minimal-ubuntu20.04-py38-cpu-inference

### README file 

### Overview 

**Description**: AzureML minimal/Ubuntu 20.04/Python 3.8 cpu environment.

**Version**: 10

**Try it**: [https://ml.azure.com/registries/azureml/environments/minimal-ubuntu20.04-py38-cpu-inference/version/10](https://ml.azure.com/registries/azureml/environments/minimal-ubuntu20.04-py38-cpu-inference/version/10)

## Image

### mcr.microsoft.com/azureml/curated/minimal-ubuntu20.04-py38-cpu-inference:10

## Docker context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/inference-base-2004@sha256:3b213db3872b3161e81ce2a44c1713c079dfaa99a7fde2cf338230d3866f0063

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

### Asset Tags 

- Inferencing
- OS : Ubuntu20.04
- Preview