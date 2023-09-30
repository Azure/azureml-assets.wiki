# llm-dbcopilot-embeddings

## Overview 

**Description**: An environment for Large Language Model Retrieval Augmented Generation standard grounding database components.

**Version**: 24

### Tags 

`Preview` 

**View in Studio**: [https://ml.azure.com/registries/azureml/environments/llm-dbcopilot-embeddings/version/24](https://ml.azure.com/registries/azureml/environments/llm-dbcopilot-embeddings/version/24)

**Docker image**: mcr.microsoft.com/azureml/curated/llm-dbcopilot-embeddings:24

## Docker build context

### Dockerfile

```dockerfile
FROM mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04:20230919.v1

# Set the shared environment path
ENV AZUREML_CONDA_ENVIRONMENT_PATH /azureml-envs/dbcopilot
ENV PATH $AZUREML_CONDA_ENVIRONMENT_PATH/bin:$PATH

# Create conda environment
COPY conda_dependencies.yaml .
RUN conda env create -p $AZUREML_CONDA_ENVIRONMENT_PATH -f conda_dependencies.yaml -q && \
    rm conda_dependencies.yaml && \
    conda run -p $AZUREML_CONDA_ENVIRONMENT_PATH pip cache purge && \
    conda clean -a -y

USER root

# ODBC
# adding custom MS repository
RUN curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add -
RUN curl https://packages.microsoft.com/config/debian/11/prod.list > /etc/apt/sources.list.d/mssql-release.list

# install SQL Server drivers
# install SQL Server tools
RUN apt-get update && ACCEPT_EULA=Y apt-get install -y msodbcsql18 mssql-tools18
RUN echo 'export PATH="$PATH:/opt/mssql-tools18/bin"' >> ~/.bashrc
RUN /bin/bash -c "source ~/.bashrc"

## Install dbcopilot
COPY ./extra_requirements.txt ./
RUN pip install -r extra_requirements.txt

# fix for https://portal.microsofticm.com/imp/v3/incidents/incident/418102604/summary
RUN pip install cryptography==41.0.4
RUN pip install langchain==0.0.236

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
    # utilities for keeping Debian and OpenJDK CA certificates in sync
    ca-certificates p11-kit wget \
    ; \
    rm -rf /var/lib/apt/lists/*

ENV JAVA_HOME /usr/local/openjdk-21
ENV PATH $JAVA_HOME/bin:$PATH

# Default to UTF-8 file.encoding
ENV LANG C.UTF-8

# https://jdk.java.net/
# >
# > Java Development Kit builds, from Oracle
# >
ENV JAVA_VERSION 21-ea+22

COPY setup.sh .
RUN bash setup.sh
```

### extra_requirements.txt

```txt
## Install dbcopilot
--extra-index-url https://azuremlsdktestpypi.azureedge.net/dbcopilot
dbcopilot==0.4.20230809.3
--extra-index-url https://azuremlsdktestpypi.azureedge.net/dbcopilottool
db_copilot_tool==0.1.8
## Install promptflow
--extra-index-url https://azuremlsdktestpypi.azureedge.net/promptflow/
promptflow-sdk-bundle==0.0.100832450
## Install embeddingstore
--extra-index-url https://azuremlsdktestpypi.azureedge.net/promptflow/
promptflow_vectordb==0.1.1
```

### setup.sh

```sh
set -eux;
arch="$(dpkg --print-architecture)";
case "$arch" in
'amd64')
downloadUrl='https://download.java.net/java/GA/jdk21/fd2272bbf8e04c3dbaee13770090416c/35/GPL/openjdk-21_linux-x64_bin.tar.gz';
downloadSha256='a30c454a9bef8f46d5f1bf3122830014a8fbe7ac03b5f8729bc3add4b92a1d0a';
;;
*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;;
esac;

savedAptMark="$(apt-mark showmanual)";

wget --progress=dot:giga -O openjdk.tgz "$downloadUrl";
echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -;

mkdir -p "$JAVA_HOME";
tar --extract \
--file openjdk.tgz \
--directory "$JAVA_HOME" \
--strip-components 1 \
--no-same-owner \
;
rm openjdk.tgz*;

apt-mark auto '.*' > /dev/null;
[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null;
apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=true;

# update "cacerts" bundle to use Debian's CA certificates (and make sure it stays up-to-date with changes to Debian's store)
# see https://github.com/docker-library/openjdk/issues/327
#     http://rabexc.org/posts/certificates-not-working-java#comment-4099504075
#     https://salsa.debian.org/java-team/ca-certificates-java/blob/3e51a84e9104823319abeb31f880580e46f45a98/debian/jks-keystore.hook.in
#     https://git.alpinelinux.org/aports/tree/community/java-cacerts/APKBUILD?id=761af65f38b4570093461e6546dcf6b179d2b624#n29
mkdir -p /etc/ca-certificates/update.d;
ls -al /etc/ca-certificates;
{
echo '#!/usr/bin/env bash';
echo 'set -Eeuo pipefail';
echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"';
} > /etc/ca-certificates/update.d/docker-openjdk;
chmod +x /etc/ca-certificates/update.d/docker-openjdk;
/etc/ca-certificates/update.d/docker-openjdk;
update-ca-certificates;

# https://github.com/docker-library/openjdk/issues/331#issuecomment-498834472
find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;
ldconfig;

# https://github.com/docker-library/openjdk/issues/212#issuecomment-420979840
# https://openjdk.java.net/jeps/341
java -Xshare:dump;

# basic smoke test
fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;
javac --version;
java --version
```

### conda_dependencies.yaml

```yaml
name: llm-dbcopilot-embeddings
channels:
  - conda-forge
  - anaconda
dependencies:
  - python=3.8
  - pip=21.3.1
  - pip:
      - azureml-rag[cognitive_search,data_generation]>=0.2.7
      - langchain==0.0.236
      - azureml-contrib-services
      - azure-identity==1.14.0
      - azureml-core==1.53.0
      - azure-ai-ml==1.10.1
      - azure-kusto-data==4.2.0
      - plotly~=5.13.1
      - recognizers-text-suite~=1.0.2a2
      - applicationinsights~=0.11.10
      - azure-cosmos~=4.4.0

```