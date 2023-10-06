# responsibleai-vision-ubuntu20.04-py38-cpu

## Overview 

**Description**: AzureML Responsible AI Vision environment.

**Version**: 35

### Tags 

`OS : Ubuntu20.04`  `Training`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/responsibleai-vision-ubuntu20.04-py38-cpu/version/35](https://ml.azure.com/registries/azureml/environments/responsibleai-vision-ubuntu20.04-py38-cpu/version/35)

**Docker image**: mcr.microsoft.com/azureml/curated/responsibleai-vision-ubuntu20.04-py38-cpu:35

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20231002.v1
# Install OpenCV native dependencies
RUN apt-get update
RUN apt-get install -y python3-opencv
RUN apt-get remove -y libavutil56 libswresample3 libavformat58 libavcodec58 libswscale5 libopenexr24

ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/responsibleai-vision

# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

RUN pip install --pre 'azure-ai-ml' 'azure-storage-blob<=12.13.0'

# Install azureml packages
RUN pip install 'azureml-core==1.53.0' \
                'azureml-mlflow==1.53.0' \
                'azureml-rai-utils==0.0.6'

RUN pip install 'azureml-dataset-runtime==1.53.0' \
                'azureml-automl-dnn-vision==1.53.2'

RUN pip install 'shap==0.41.0' \
                'interpret-community==0.30.0' \
                'Pillow>=9.1.0' \
                'Werkzeug==2.2.3' \
                'setuptools>=65.5.1' \
                'numpy==1.22.0' \
                'scipy==1.10.0' \
                'statsmodels==0.14.0' \
                'torch==1.13.1'

RUN pip freeze

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH $AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

```

### conda_dependencies.yaml

```yaml
name: responsibleai-vision
channels:
  - conda-forge
  - defaults
  - anaconda
  - pytorch
dependencies:
  - python=3.8
  - pip
  - pytorch
  - torchvision
  - captum
  - cpuonly
  - pycocotools==2.0.4
  - pip:
    - responsibleai~=0.30.0
    - raiwidgets~=0.30.0
    # Required since azureml-automl-dnn-vision uses a fig.save_fig method with
    # some parameters such as quality=100, optimizer=True, progressive=True which are only
    # supported until matplotlib 3.5.3. There is a fix in dnn-vision which will be rolled out soon
    # post which this pin can be removed.
    - matplotlib<=3.5.3
    - pyarrow
    - mlflow
    - markupsafe<2.1.0
    - itsdangerous==2.0.1
    - vision_explanation_methods
    - ml_wrappers
    - responsibleai-vision==0.3.1
    - opencv-python==4.3.0.36
    - click<8.0.0
    - mltable==1.4.1
    - fastai
    - ipython<8.13
    - typing-extensions<4.6.1

```