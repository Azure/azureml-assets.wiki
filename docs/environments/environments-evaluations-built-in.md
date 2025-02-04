# evaluations-built-in

## Overview 

Python environment for running promptflow-evals based evaluators.

**Version**: 15

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/evaluations-built-in/version/15](https://ml.azure.com/registries/azureml/environments/evaluations-built-in/version/15)

**Docker image**: mcr.microsoft.com/azureml/curated/evaluations-built-in:15

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04:20250202.v1

COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt

# Copy your Python file into the image
COPY evaluate_on_data.py /app/evaluate_on_data.py
COPY save_evaluation.py /app/save_evaluation.py
ADD online_eval /app/online_eval
```