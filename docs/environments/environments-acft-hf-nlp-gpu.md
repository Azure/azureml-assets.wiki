# acft-hf-nlp-gpu

## Overview 

**Description**: Environment used by Hugging Face NLP Finetune components

**Version**: 8

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/8](https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/8)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-hf-nlp-gpu:8

## Docker build context

### Dockerfile

```dockerfile
#PTCA image
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch1131@sha256:ef83a69c2c35c3773c0f33a1f580026904c94daa7fc7399d300f27edd17878b8

# ls root dir
RUN ls -lh

USER root
RUN apt-get -y update

COPY requirements.txt .
RUN pip install "azureml-evaluate-mlflow==0.0.10"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

# Check versions
RUN pip list

```

### requirements.txt

```txt
azureml-acft-accelerator==0.0.10
azureml-acft-contrib-hf-nlp==0.0.10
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

```