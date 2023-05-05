## mldesigner-minimal

### README file 

### Overview 

**Description**: CPU based environment for pipelines (ML Designer) minimal version.

**Version**: 6

**Try it**: [https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/6](https://ml.azure.com/registries/azureml/environments/mldesigner-minimal/version/6)

## Image

### mcr.microsoft.com/azureml/curated/mldesigner-minimal:6

## Docker context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04@sha256:933ab722cfeef8fe10b0b496852485b1d76d0f8d241ede51c79370c23eb896f0

WORKDIR /

ENV CONDA_PREFIX=/azureml-envs/mldesigner-minimal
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

### conda_dependencies.yaml

```yaml
name: mldesigner-minimal
channels:
- conda-forge
dependencies:
- python=3.8.13
- pip=21.3.1
- pip:
  - mldesigner==0.1.0b12
  - cryptography==39.0.1

```

### Asset Tags 

- OS : Ubuntu20.04
- Python : 3.8