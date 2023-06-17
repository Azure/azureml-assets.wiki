# acft-hf-nlp-gpu

## Overview 

**Description**: Environment used by Hugging Face NLP Finetune components

**Version**: 12

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/12](https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/12)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-hf-nlp-gpu:12

## Docker build context

### Dockerfile

```dockerfile
#PTCA image
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch1131@sha256:ae07a4ceebc4fc4960f038d9a238e820287d3b06f982b5035499d27581abb8bf

# ls root dir
RUN ls -lh

USER root
RUN apt-get -y update
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install "azureml-evaluate-mlflow==0.0.14.post1"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

# Check versions
RUN pip list

```

### requirements.txt

```txt
azureml-acft-accelerator==0.0.14
azureml-acft-contrib-hf-nlp==0.0.14
mltable==1.3.0
datasets==2.12.0
mpi4py==3.1.4
sentencepiece==0.1.99
transformers==4.29.1
optimum==1.6.4
accelerate==0.19.0
diffusers==0.16.1
onnxruntime-training==1.14.1
rouge-score==0.1.2
sacrebleu==2.2.1
mlflow==2.3.2
mlflow-skinny==2.3.2

```