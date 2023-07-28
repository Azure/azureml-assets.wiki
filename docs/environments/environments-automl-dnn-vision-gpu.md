# automl-dnn-vision-gpu

## Overview 

**Description**: GPU based environment for finetuning AutoML legacy models for image tasks.

**Version**: 2

### Tags 

`OS : Ubuntu20.04`  `Training`  `Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/automl-dnn-vision-gpu/version/2](https://ml.azure.com/registries/azureml/environments/automl-dnn-vision-gpu/version/2)

**Docker image**: mcr.microsoft.com/azureml/curated/automl-dnn-vision-gpu:2

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-cuda11.1-cudnn8-ubuntu20.04:20230727.v1

ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/azureml-automl-dnn-vision-gpu
# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

COPY --from=mcr.microsoft.com/azureml/mlflow-ubuntu20.04-py38-cpu-inference:20230306.v3 /var/mlflow_resources/mlflow_score_script.py /var/mlflow_resources/mlflow_score_script.py

ENV MLFLOW_MODEL_FOLDER="mlflow-model"
# ENV AML_APP_ROOT="/var/mlflow_resources"
# ENV AZUREML_ENTRY_SCRIPT="mlflow_score_script.py"

ENV ENABLE_METADATA=true

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH && \
    conda clean -a -y

ENV LD_LIBRARY_PATH $AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

```

### conda_dependencies.yaml

```yaml
name: automl-dnn-vision-gpu
channels:
- conda-forge
- cerebis
dependencies:
- python=3.8
- pip=21.3.1
- numpy~=1.22.3
- libffi=3.3
- pycocotools=2.0.4
- shap=0.39.0
- recordclass=0.14.3
- llvmlite=0.36.0
- setuptools=65.5.1
- wheel=0.38.1
- pip:
  - --extra-index-url https://download.pytorch.org/whl/cu113
  - torch==1.11.0+cu113
  - torchvision==0.12.0+cu113
  - cryptography==41.0.0
  - azureml-mlflow==1.52.0
  - azureml-dataset-runtime==1.52.0
  - azureml-telemetry==1.52.0
  - azureml-responsibleai==1.52.0
  - azureml-automl-core==1.52.0.post1
  - azureml-automl-runtime==1.52.0.post1
  - azureml-train-automl-client==1.52.0
  - azureml-defaults==1.52.0
  - azureml-interpret==1.52.0
  - azureml-train-automl-runtime==1.52.0
  - azureml-automl-dnn-vision==1.52.0.post1
  - azureml-dataprep>=2.24.4
```