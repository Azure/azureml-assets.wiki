# acft-hf-nlp-gpu

## Overview 

**Description**: Environment used by Hugging Face NLP Finetune components

**Version**: 9

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/9](https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/9)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-hf-nlp-gpu:9

## Docker build context

### Dockerfile

```dockerfile
#PTCA image
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch1131@sha256:c368e4e0f5b7ac9ff002b2a1e3f794af1dc2eef4ff63bc1f39b1072bb7a264a0

# ls root dir
RUN ls -lh

USER root
RUN apt-get -y update

COPY requirements.txt .

RUN pip install "azureml-evaluate-mlflow==0.0.11"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

# Check versions
RUN pip list

```

### requirements.txt

```txt
azureml-acft-accelerator==0.0.11
azureml-acft-contrib-hf-nlp==0.0.11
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