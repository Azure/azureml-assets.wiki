# acpt-pytorch-2.0-cuda11.7

## Overview 

**Description**: Recommended environment for Deep Learning in public preview with PyTorch on Azure containing the Azure ML SDK with the latest compatible versions of Ubuntu, Python, PyTorch, CUDA\RocM, combined with optimizers like ORT Training,+DeepSpeed+MSCCL+ORT MoE and more. The image introduces newly released PyTorch 2.0 for early testing, and preview of new fastcheckpointing capability called Nebula. Azure Container Registry:mcr.microsoft.com/azureml/curated/acpt-pytorch-2.0-cuda11.7

**Version**: 14

### Tags 

`PyTorch : 2.0`  `GPU : Cuda11`  `OS : Ubuntu20.04`  `Training`  `Preview`  `Python : 3.8`  `DeepSpeed : 0.8.2`  `ONNXRuntime : 1.14.1`  `torch_ORT : 1.14.0`  `Checkpointing:Nebula : 0.16.2 (Preview)` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acpt-pytorch-2.0-cuda11.7/version/14](https://ml.azure.com/registries/azureml/environments/acpt-pytorch-2.0-cuda11.7/version/14)

**Docker image**: mcr.microsoft.com/azureml/curated/acpt-pytorch-2.0-cuda11.7:14

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/aifx/stable-ubuntu2004-cu117-py38-torch200:biweekly.202308.1

# Install pip dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir

# Inference requirements
COPY --from=mcr.microsoft.com/azureml/o16n-base/python-assets:20230419.v1 /artifacts /var/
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

RUN source /opt/conda/bin/activate base && \
    pip uninstall --yes cryptography && \
    pip install cryptography>=41.0.2
```

### requirements.txt

```txt
azureml-core==1.52.0
azureml-dataset-runtime==1.52.0
azureml-defaults==1.52.0
azure-ml==0.0.1
azure-ml-component==0.9.18.post2
azureml-mlflow==1.52.0
azureml-contrib-services==1.52.0
azureml-contrib-services==1.52.0
azureml-automl-common-tools==1.52.0
torch-tb-profiler~=0.4.0
azureml-inference-server-http~=0.8.0
inference-schema~=1.5.0
MarkupSafe==2.1.2
regex
pybind11
cryptography>=41.0.2
aiohttp>=3.8.5
```