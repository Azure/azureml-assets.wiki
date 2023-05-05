## pytorch-1.13-cuda11.7

## Overview 

**Description**: Recommended environment for Deep Learning in public preview with PyTorch on Azure containing the Azure ML SDK with the latest compatible versions of Ubuntu, Python, PyTorch, CUDA\RocM, combined with optimizers like ORT Training,+DeepSpeed+MSCCL+ORT MoE and more.

**Version**: 1

### Tags 

`PyTorch : 1.13`  `GPU : Cuda11`  `OS : Ubuntu20.04`  `Training`  `Preview`  `Python : 3.8`  `DeepSpeed : 0.7.3`  `ONNXRuntime : 1.13.1` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/pytorch-1.13-cuda11.7/version/1](https://ml.azure.com/registries/azureml/environments/pytorch-1.13-cuda11.7/version/1)

**Docker image**: mcr.microsoft.com/azureml/curated/pytorch-1.13-cuda11.7:1

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch1130:biweekly.202302.1

# Install pip dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Inference requirements
COPY --from=mcr.microsoft.com/azureml/o16n-base/python-assets:20220607.v1 /artifacts /var/
RUN /var/requirements/install_system_requirements.sh && \
    cp /var/configuration/rsyslog.conf /etc/rsyslog.conf && \
    cp /var/configuration/nginx.conf /etc/nginx/sites-available/app && \
    ln -sf /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app && \
    rm -f /etc/nginx/sites-enabled/default
ENV SVDIR=/var/runit
ENV WORKER_TIMEOUT=400
EXPOSE 5001 8883 8888

# support Deepspeed launcher requirement of passwordless ssh login
RUN apt-get update
RUN apt-get install -y openssh-server openssh-client


```

### requirements.txt

```txt
ipykernel~=6.20.2
azureml-core==1.48.0
azureml-dataset-runtime==1.48.0
azureml-defaults==1.48.0
azure-ml==0.0.1
azure-ml-component==0.9.17
azureml-mlflow==1.48.0
azureml-contrib-services==1.48.0
azureml-contrib-services==1.48.0
torch-tb-profiler~=0.4.0
py-spy==0.3.12
debugpy~=1.6.3
azure-ai-ml==1.2.0
azureml-inference-server-http~=0.7.0
inference-schema~=1.4.2.1
MarkupSafe==2.0.1
regex
pybind11
```