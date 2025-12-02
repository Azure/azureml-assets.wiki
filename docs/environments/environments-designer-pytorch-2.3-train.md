# designer-pytorch-2.3-train

## Overview 

AzureML Designer PyTorch Train image

**Version**: 16

### Tags 

`Python : 3.12.8`  `OS : Ubuntu22.04` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/designer-pytorch-2.3-train/version/16](https://ml.azure.com/registries/azureml/environments/designer-pytorch-2.3-train/version/16)

**Docker image**: mcr.microsoft.com/azureml/curated/designer-pytorch-2.3-train:16

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04:20251130.v1

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/designer-pytorch-2.3-train
ENV CONDA_DEFAULT_ENV=$CONDA_PREFIX
ENV PATH=$CONDA_PREFIX/bin:$PATH

# This is needed for mpi to locate libpython
ENV LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH


# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $CONDA_PREFIX -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $CONDA_PREFIX pip cache purge && \
    conda clean -a -y


```