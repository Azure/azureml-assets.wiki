## acft-hf-nlp-gpu

## Overview 

**Description**: Environment used by Hugging Face NLP Finetune components

**Version**: 6

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/6](https://ml.azure.com/registries/azureml/environments/acft-hf-nlp-gpu/version/6)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-hf-nlp-gpu:6

## Docker build context

### Dockerfile

```dockerfile
#PTCA image
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch1131@sha256:622c1b282f94ead6d4530f7b7cb08bde67c55f757bcbb0ae13f267f1ce214798

# ls root dir
RUN ls -lh

USER root
RUN apt-get -y update

COPY requirements.txt .
RUN pip install "azureml-evaluate-mlflow==0.0.6.post1"
RUN pip install -r requirements.txt --no-cache-dir
RUN python -m nltk.downloader punkt

# Check versions
RUN pip list

```

### requirements.txt

```txt
azureml-acft-accelerator==0.0.6.post2
azureml-acft-contrib-hf-nlp==0.0.6.post2
mltable==1.3.0
datasets==2.3.2
mpi4py==3.1.3
accelerate==0.11.0
optimum==1.6.4
transformers==4.26.1
onnxruntime-training==1.14.1
rouge-score==0.1.2
sacrebleu==2.2.1

```