# evaluations-built-in

## Overview 

Python environment for running promptflow-evals based evaluators.

**Version**: 19

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/evaluations-built-in/version/19](https://ml.azure.com/registries/azureml/environments/evaluations-built-in/version/19)

**Docker image**: mcr.microsoft.com/azureml/curated/evaluations-built-in:19

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi5.0-ubuntu24.04:20250331.v1

COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt

# Copy your Python file into the image
COPY evaluate_on_data.py /app/evaluate_on_data.py
COPY model_target.py /app/model_target.py
COPY save_evaluation.py /app/save_evaluation.py
ADD online_eval /app/online_eval
```