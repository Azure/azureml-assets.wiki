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
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2004-cu117-py38-torch201:biweekly.202310.1

USER root

RUN apt-get update && apt-get -y upgrade
RUN pip install --upgrade pip

COPY requirements.txt .

RUN pip install "azureml-metrics[all]==0.0.27" && \
    pip install "azureml-evaluate-mlflow"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

```

### requirements.txt

```txt
azureml-acft-accelerator==0.0.29
azureml_acft_common_components==0.0.29
azureml-acft-contrib-hf-nlp==0.0.29
mltable==1.5.0
datasets==2.12.0
mpi4py==3.1.4
sentencepiece==0.1.99
transformers==4.34.0
optimum==1.11.0
accelerate==0.21.0
diffusers==0.18.0
onnxruntime-training==1.15.1
rouge-score==0.1.2
sacrebleu==2.2.1
bitsandbytes==0.41.0
einops==0.6.1
scipy==1.10.0
aiohttp==3.8.5
certifi==2023.07.22
numpy==1.22
peft==0.4.0
deepspeed==0.9.5

```