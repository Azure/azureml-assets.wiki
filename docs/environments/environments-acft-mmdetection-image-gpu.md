# acft-mmdetection-image-gpu

## Overview 

**Description**: Environment used by MMDetection Image Finetune components

**Version**: 3

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acft-mmdetection-image-gpu/version/3](https://ml.azure.com/registries/azureml/environments/acft-mmdetection-image-gpu/version/3)

**Docker image**: mcr.microsoft.com/azureml/curated/acft-mmdetection-image-gpu:3

## Docker build context

### Dockerfile

```dockerfile
# PTCA image
FROM mcr.microsoft.com/aifx/acpt/vision/stable-ubuntu2004-cu117-py38-torch1131:biweekly.202309.1.v1

USER root
RUN apt-get -y update

# Install required packages from pypi
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# # # Install mmcv-full and mmdet
# RUN pip install openmim
RUN mim install mmcv-full==1.7.1
# # Note that MMDet installs pycocotools
# Note: mmdet should be installed via mim to access the model zoo config folder.
RUN mim install mmdet==2.28.2

```

### requirements.txt

```txt
azureml-metrics[image]==0.0.26
azureml-evaluate-mlflow==0.0.29
azureml-acft-accelerator==0.0.29
azureml-acft-common-components[image]==0.0.26
azureml-acft-image-components==0.0.29
azureml-core==1.52.0
azure-ai-ml==1.5.0
requests
datasets==2.14.5
transformers==4.33.0
optimum==1.13.1
accelerate==0.22.0
diffusers==0.20.2
openmim==0.3.9
certifi==2023.07.22
cryptography==41.0.3
setuptools==67.6.0
```