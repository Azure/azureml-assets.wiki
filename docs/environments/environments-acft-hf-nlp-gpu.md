# acft-hf-nlp-gpu

## Overview 

**Description**: Environment used by Hugging Face NLP Finetune components

**Version**: 15

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/15](https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/15)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-hf-nlp-gpu:15

## Docker build context

### Dockerfile

```dockerfile
#PTCA image
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch1131:biweekly.202307.1

USER root
RUN apt-get -y update
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install "azureml-evaluate-mlflow==0.0.16"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

```

### requirements.txt

```txt
azureml-acft-accelerator==0.0.16
azureml-acft-contrib-hf-nlp==0.0.16
mltable==1.4.1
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

```