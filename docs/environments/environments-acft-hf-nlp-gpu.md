# acft-hf-nlp-gpu

## Overview 

**Description**: Environment used by Hugging Face NLP Finetune components

**Version**: 25

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/25](https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/25)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-hf-nlp-gpu:25

## Docker build context

### Dockerfile

```dockerfile
#PTCA image
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2004-cu117-py38-torch201:biweekly.202310.1.v2

USER root

RUN apt-get update && apt-get -y upgrade
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install "azureml-metrics[all]==0.0.27" && \
    pip install "azureml-evaluate-mlflow"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

```