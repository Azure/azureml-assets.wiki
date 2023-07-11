# acft-hf-nlp-gpu

## Overview 

**Description**: Environment used by Hugging Face NLP Finetune components

**Version**: 14

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/14](https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/14)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-hf-nlp-gpu:14

## Docker build context

### Dockerfile

```dockerfile
#PTCA image
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch1131@sha256:9591af8913c031eeefb1458a4b039120cb8a065235cdaf789c2bd35ee12c34a4

# ls root dir
RUN ls -lh

USER root
RUN apt-get -y update
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install "azureml-evaluate-mlflow==0.0.18.post1"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

# Check versions
RUN pip list

```

### requirements.txt

```txt
azureml-acft-accelerator==0.0.18
azureml-acft-contrib-hf-nlp==0.0.18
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