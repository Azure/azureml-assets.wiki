# automl-gpu

## Overview 

**Description**: An environment for automl inferencing (part of demand forecasting).

**Version**: 1

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/automl-gpu/version/1](https://ml.azure.com/registries/azureml/environments/automl-gpu/version/1)

**Docker image**: mcr.microsoft.com/azureml/curated/automl-gpu:1

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-cuda11.1-cudnn8-ubuntu20.04:20230628.v1

ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/automl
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
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

```

### conda_dependencies.yaml

```yaml
name: automl-gpu
channels:
- anaconda
- conda-forge
dependencies:
- python=3.8
- pip=22.1.2
- pytorch=1.9.0
- numpy~=1.22.3
- scikit-learn=0.22.1
- pandas~=1.1.5
- py-xgboost=1.3.3
- holidays=0.10.3
- cudatoolkit=11.1
- pyopenssl=23.2.0
- psutil>=5.2.2,<6.0.0
- GitPython=3.1.30
- scipy~=1.7.0
- tqdm
- setuptools=65.5.1
- wheel=0.38.1
- openssl=1.1.1s
- pip:
  - inference-schema
  - cryptography==41.0.0
  - azureml-core==1.52.0
  - azureml-mlflow==1.52.0
  - azureml-defaults==1.52.0
  - azureml-telemetry==1.52.0
  - azureml-interpret==1.52.0
  - azureml-responsibleai==1.52.0
  - azureml-automl-core==1.52.0.post1
  - azureml-automl-runtime==1.52.0.post1
  - azureml-train-automl-client==1.52.0
  - azureml-train-automl-runtime==1.52.0
  - azureml-dataset-runtime==1.52.0
  - azureml-contrib-dataset==1.52.0
  - azureml-train-automl==1.52.0
  - azureml-contrib-automl-dnn-forecasting==1.52.0
  - https://aka.ms/automl-resources/packages/en_core_web_sm-2.1.0.tar.gz
  - spacy==2.1.8
  - fbprophet==0.7.1
  - pystan==2.19.1.1
  - py-cpuinfo==5.0.0
```