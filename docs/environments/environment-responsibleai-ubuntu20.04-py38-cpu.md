## responsibleai-ubuntu20.04-py38-cpu

### README file 

### Overview 

**Description**: AzureML Responsible AI environment.

**Version**: 18

**Try it**: [https://ml.azure.com/registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/version/18](https://ml.azure.com/registries/azureml/environments/responsibleai-ubuntu20.04-py38-cpu/version/18)

## Image

### mcr.microsoft.com/azureml/curated/responsibleai-ubuntu20.04-py38-cpu:18

## Docker context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:933ab722cfeef8fe10b0b496852485b1d76d0f8d241ede51c79370c23eb896f0

ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/responsibleai

# Install wkhtmltopdf for pdf rendering from html
RUN apt-get -y update && apt-get -y install wkhtmltopdf

# Prepend path to AzureML conda environment
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

RUN pip install --pre 'azure-ai-ml' 'azure-storage-blob<=12.13.0' 'numpy<1.24.0'

# no-deps install for domonic due to unresolvable dependencies requirment on urllib3 and requests.
# score card rendering is using domonic only for the html elements composer which does not involve requests or urllib3
RUN pip install --no-deps 'charset-normalizer==2.0.12' \
                          'cssselect==1.1.0' \
                          'elementpath==2.5.0' \
                          'html5lib==1.1' \
                          'webencodings==0.5.1' \
                          'domonic==0.9.10'

# Install azureml packages
RUN pip install 'azureml-dataset-runtime==1.50.0' \
                'azureml-core==1.50.0' \
                'azureml-mlflow==1.50.0' \
                'azureml-telemetry==1.50.0'

# To resolve vulnerability issue
RUN pip install 'Werkzeug==2.2.3'

RUN pip freeze

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH $AZUREML_CONDA_ENVIRONMENT_PATH/lib:$LD_LIBRARY_PATH

```

### conda_dependencies.yaml

```yaml
name: responsibleai
channels:
  - conda-forge
  - defaults
  - anaconda
dependencies:
  - python=3.8
  - pip
  - pip:
    - responsibleai~=0.26.0
    - raiwidgets~=0.26.0
    - pyarrow
    - markupsafe<=2.0.1
    - itsdangerous==2.0.1
    - mlflow
    - scikit-learn<1.1
    - pdfkit==1.0.0
    - plotly==5.6.0
    - kaleido==0.2.1
    - mltable==1.0.0
    - responsibleai-tabular-automl==0.2.3
    - https://publictestdatasets.blob.core.windows.net/packages/pypi/raiwidgets_big_data/raiwidgets_big_data-0.2.0-py3-none-any.whl

```

### Asset Tags 

- OS : Ubuntu20.04
- Preview
- Training