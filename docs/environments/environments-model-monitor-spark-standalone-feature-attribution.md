# model-monitor-spark-standalone-feature-attribution

## Overview 

**Description**: Spark environment for running model monitor feature attribution jobs on AzureML compute clusters.

**Version**: 2

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/model-monitor-spark-standalone-feature-attribution/version/2](https://ml.azure.com/registries/azureml/environments/model-monitor-spark-standalone-feature-attribution/version/2)

**Docker image**: mcr.microsoft.com/azureml/curated/model-monitor-spark-standalone-feature-attribution:2

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/minimal-ubuntu20.04-py38-cpu-inference:latest

USER root:root

# Install Java
RUN mkdir -p /usr/share/man/man1
RUN apt-get update -y && \
    apt-get install -y openjdk-8-jre libfuse-dev
ENV JAVA_HOME='/usr/lib/jvm/java-8-openjdk-amd64'

# Install Apache Spark
RUN wget -q https://archive.apache.org/dist/spark/spark-3.5.0/spark-3.5.0-bin-hadoop3.tgz && \
   tar xzf spark-3.5.0-bin-hadoop3.tgz -C /opt && \
   mv /opt/spark-3.5.0-bin-hadoop3 /opt/spark && \
   rm spark-3.5.0-bin-hadoop3.tgz
ENV SPARK_HOME=/opt/spark
ENV PYSPARK_PYTHON=python
ENV PYTHONPATH=$PYTHONPATH:$SPARK_HOME/python
ENV PATH=$PATH:$SPARK_HOME/sbin

# Install additional packages
WORKDIR /
COPY requirements.txt .
RUN pip install -r requirements.txt && rm requirements.txt

# Set the entrypoint script
RUN mkdir /scripts
WORKDIR /scripts
COPY entrypoint.sh /scripts/
RUN chmod +x /scripts/entrypoint.sh
ENTRYPOINT ["/bin/sh", "/scripts/entrypoint.sh"]

```

### entrypoint.sh

```sh
echo "SPARK_WORKLOAD: $1"
if [ "$1" = "Leader" ]; then
    # start master server
    start-master.sh -p 7077

    # start history server
    start-history-server.sh
else
    # start worker node
    start-worker.sh spark://spark-master:7077
fi

```

### requirements.txt

```txt
azureml-mlflow>=1.49.0
cryptography>=41.0.4
mltable>=1.4.1
py4j~=0.10.9.7
responsibleai~=0.29.0
scikit-learn<1.1

```