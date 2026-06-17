# acpt-pytorch-2.2-cuda12.1

## Overview 

Recommended environment for Deep Learning in public preview with PyTorch on Azure containing the Azure ML SDK with the latest compatible versions of Ubuntu, Python, PyTorch, CUDA\RocM, combined with optimizers like ORT Training,+DeepSpeed+MSCCL+ORT MoE and more. The image introduces newly released PyTorch 2.1 for early testing, and preview of new fastcheckpointing capability called Nebula.  Azure Container Registry:acptdev.azurecr.io/test/public/aifx/acpt/stable-ubuntu2004-cu121-py310-torch212

**Version**: 53

### Tags 

`PyTorch : 2.2`  `GPU : Cuda12`  `OS : Ubuntu20.04`  `Training`  `Preview`  `Python : 3.10`  `DeepSpeed : 0.13.1`  `ONNXRuntime : 1.17.1`  `torch_ORT : 1.17.0`  `Checkpointing:Nebula : 0.16.10` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acpt-pytorch-2.2-cuda12.1/version/53](https://ml.azure.com/registries/azureml/environments/acpt-pytorch-2.2-cuda12.1/version/53)

**Docker image**: mcr.microsoft.com/azureml/curated/acpt-pytorch-2.2-cuda12.1:53

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu126-py310-torch280:biweekly.202606.2.v1

# Base conda env (Python 3.13) security floors. Tool-based parent checks on 2026-05-26
# showed requests only requires urllib3<3/idna<4, pydantic-settings only requires
# python-dotenv>=0.21.0, and click parents do not require a CVE-safe floor yet.
# pip is a root packaging tool and VCM also scans the ptca conda-meta record.
RUN conda install -n ptca -c conda-forge -y 'pip>=26.1' && \
    conda install -n base -c conda-forge -y 'pip>=26.1' 'conda=26.3.2' && \
    conda run -n base python -m pip install --upgrade --no-cache-dir \
        'python-dotenv>=1.2.2' \
        'urllib3>=2.7.0' \
        'idna>=3.15' \
        'click>=8.3.3' \
        'aiohttp>=3.14.0' && \
    conda run -n ptca python -m pip install --upgrade --no-cache-dir \
        'urllib3>=2.7.0' \
        'idna>=3.15' && \
    conda clean -a -y && \
    rm -rf /opt/conda/pkgs

# Install pip dependencies (runs in default PTCA conda env)
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir


# Inference requirements
COPY --from=mcr.microsoft.com/azureml/o16n-base/python-assets:20230419.v1 /artifacts /var/
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
        libunwind8 \
        libxml++2.6-2v5 \
        nginx-light \
        psmisc \
        rsyslog \
        runit \
        unzip && \
    apt-get clean && rm -rf /var/lib/apt/lists/* && \
    cp /var/configuration/rsyslog.conf /etc/rsyslog.conf && \
    cp /var/configuration/nginx.conf /etc/nginx/sites-available/app && \
    ln -sf /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app && \
    rm -f /etc/nginx/sites-enabled/default

ENV SVDIR=/var/runit
ENV WORKER_TIMEOUT=400
EXPOSE 5001 8883 8888

# Deepspeed launcher requires passwordless ssh; server side not in base image
RUN apt-get update && apt-get install -y openssh-server && rm -rf /var/lib/apt/lists/*

```