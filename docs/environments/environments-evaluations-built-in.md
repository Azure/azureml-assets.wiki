# evaluations-built-in

## Overview 

Python environment for running promptflow-evals based evaluators.

**Version**: 2

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/evaluations-built-in/version/2](https://ml.azure.com/registries/azureml/environments/evaluations-built-in/version/2)

**Docker image**: mcr.microsoft.com/azureml/curated/evaluations-built-in:2

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04:latest

COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt

# Copy your Python file into the image
COPY evaluate_on_data.py /app/evaluate_on_data.py
COPY save_evaluation.py /app/save_evaluation.py
```