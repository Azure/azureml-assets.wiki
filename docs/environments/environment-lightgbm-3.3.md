## lightgbm-3.3

### README file 

### Overview 

**Description**: An environment for tasks such as regression, clustering, and classification with LightGBM. Contains the Azure ML SDK and additional python packages.

**Version**: 3

**Try it**: [https://ml.azure.com/registries/azureml/environments/lightgbm-3.3/version/3](https://ml.azure.com/registries/azureml/environments/lightgbm-3.3/version/3)

## Image

### mcr.microsoft.com/azureml/curated/lightgbm-3.3:3

## Docker context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:933ab722cfeef8fe10b0b496852485b1d76d0f8d241ede51c79370c23eb896f0

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/lightgbm-3.3
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX
ENV PATH=$CONDA_PREFIX/bin:$PATH

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $CONDA_PREFIX -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y

```

### conda_dependencies.yaml

```yaml
name: lightgbm-3.3
channels:
- anaconda
- conda-forge
dependencies:
- python=3.8
- pip=21.3.1
- pandas>=1.1,<1.2
- scipy~=1.5.0
- numpy~=1.22.0
- pip:
  - wheel~=0.38.1
  - matplotlib>=3.3,<3.4
  - psutil>=5.8,<5.9
  - tqdm>=4.59,<4.60
  - ipykernel~=6.0
  - azureml-core==1.50.0
  - azureml-defaults==1.50.0
  - azureml-mlflow==1.50.0
  - azureml-telemetry==1.50.0
  - scikit-learn~=0.24.1
  - debugpy~=1.6.3
  - xgboost~=1.4.0
  - lightgbm~=3.3.5
  - distributed~=2021.10.0
  - adlfs~=0.7.0

```

### Asset Tags 

- LightGBM : 3.3
- OS : Ubuntu20.04
- OpenMpi : 4.1.0
- Preview
- Python : 3.8
- Training