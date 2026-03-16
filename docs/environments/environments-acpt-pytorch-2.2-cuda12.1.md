# acpt-pytorch-2.2-cuda12.1

## Overview 

Recommended environment for Deep Learning in public preview with PyTorch on Azure containing the Azure ML SDK with the latest compatible versions of Ubuntu, Python, PyTorch, CUDA\RocM, combined with optimizers like ORT Training,+DeepSpeed+MSCCL+ORT MoE and more. The image introduces newly released PyTorch 2.1 for early testing, and preview of new fastcheckpointing capability called Nebula.  Azure Container Registry:acptdev.azurecr.io/test/public/aifx/acpt/stable-ubuntu2004-cu121-py310-torch212

**Version**: 48

### Tags 

`PyTorch : 2.2`  `GPU : Cuda12`  `OS : Ubuntu20.04`  `Training`  `Preview`  `Python : 3.10`  `DeepSpeed : 0.13.1`  `ONNXRuntime : 1.17.1`  `torch_ORT : 1.17.0`  `Checkpointing:Nebula : 0.16.10` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/acpt-pytorch-2.2-cuda12.1/version/48](https://ml.azure.com/registries/azureml/environments/acpt-pytorch-2.2-cuda12.1/version/48)

**Docker image**: mcr.microsoft.com/azureml/curated/acpt-pytorch-2.2-cuda12.1:48

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/aifx/acpt/stable-ubuntu2204-cu118-py310-torch271:biweekly.202601.1

# Upgrade base conda packages
RUN conda install -n base -c conda-forge pip=26.0 -y
# These are from base image adding till we get new base image tag
RUN conda run -n base python -m pip install --upgrade urllib3==2.6.3 aiohttp==3.13.3 'wheel>=0.46.2' 'cryptography>=46.0.5' 'jaraco.context>=6.1.0' 


# Upgrade ptca environment conda packages
RUN conda install -c conda-forge pip=26.0 -y && \
    conda clean -a -y

# Install pip dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt --no-cache-dir


# Inference requirements
COPY --from=mcr.microsoft.com/azureml/o16n-base/python-assets:20230419.v1 /artifacts /var/
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libcurl4 \
        liblttng-ust1 \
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

RUN apt-get update && \
    apt-get install -y --only-upgrade \
        libpython3.10-stdlib \
        python3.10 \
        libpython3.10-minimal \
        python3.10-minimal \
        libpam0g \
        libpam-modules-bin \
        libpam-modules \
        libpam-runtime \
        dotnet-hostfxr-8.0 \
        dotnet-host-8.0 \
        dotnet-runtime-8.0 \
        dpkg \
        dpkg-dev \
        libbinutils \
        binutils \
        binutils-common \
        binutils-x86-64-linux-gnu \
        libctf0 \
        libctf-nobfd0 \
        libc6 \
        libc6-dev \
        libc-bin \
        libc-dev-bin \
        libdpkg-perl \
        libssh-4 \
        libxml2 \
        linux-libc-dev \
        linux-headers-generic \
        locales \
        libssl-dev \
        libssl3 \
        openssl \
        sudo && \
    apt-get clean && rm -rf /var/lib/apt/lists/* && \
    apt-get autoremove -y 

ENV SVDIR=/var/runit
ENV WORKER_TIMEOUT=400
EXPOSE 5001 8883 8888

# support Deepspeed launcher requirement of passwordless ssh login
RUN apt-get update
RUN apt-get install -y openssh-server openssh-client

# Fix Vulnerability 
# TODO: latest version of azureml-mlflow ~ 1.62.0 depends on cryptography<46.0.0
RUN pip install --upgrade --no-cache-dir 'cryptography>=46.0.5'
```