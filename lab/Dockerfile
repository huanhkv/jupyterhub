# FROM quay.io/jupyter/docker-stacks-foundation:2025-04-12
FROM quay.io/jupyter/all-spark-notebook:spark-4.1.2

USER root

RUN apt update -y && apt install apt-transport-https curl gnupg ffmpeg libsm6 libxext6 vim neovim htop git -y

USER jovyan

# Cloud
# ## GCP
# RUN echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | tee -a /etc/apt/sources.list.d/google-cloud-sdk.list \
#     && curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg \
#     && apt update -y \
#     && apt install google-cloud-cli-anthoscli -y
## AWS
RUN curl -fsSL https://awscli.amazonaws.com/v2/install.sh | bash

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

RUN mamba install -y -c conda-forge cmake=3.29.6 \
    && mamba clean -afy

RUN uv pip install --no-cache --python /opt/conda/bin/python \
    # Kubeflow Pipeline
    kfp==2.18.0 \
    kfp-pipeline-spec==2.18.0 \
    kfp-server-api==2.18.0 \

    # Jupyter
    jupyter-server-proxy \
    jupyter-collaboration \
    jupyter-resource-usage \
    jupyterlab-execute-time \
    && jupyter labextension disable @jupyterlab/git

RUN uv pip install --no-cache --python /opt/conda/bin/python \
    pyyaml==6.0.2 \
    boto3 \
    tqdm==4.70.1 \
    requests==2.34.2 \
    easydict==1.14 \
    prettytable==3.18.0 \
    numpy==2.5.4 \
    pandas==3.1.1 \
    polars==2.1.0 \
    matplotlib==3.11.2 \
    plotly==7.1.0 \
    seaborn==0.13.2 \
    # Pillow==10.3.0 \
    opencv-python==5.0.0.93 \
    # scikit-image==0.24.0 \
    imutils==0.5.4 \
    scikit-learn==1.9.1 \
    tsfresh==0.21.2 \
    optuna==5.0.0 \
    shap==0.54.1 \
    xgboost==3.4.1 \
    lightgbm==4.7.0 \
    catboost==1.2.10
    # tensorflow==2.16.2 \
    # torch==2.3.1 \
    # torchaudio==2.3.1 \
    # torchvision==0.18.1 \
    # efficientnet==1.1.1 \
    # onnx==1.16.1 \
    # onnxruntime==1.18.0 \
    # tf2onnx==1.16.1 \
    # skl2onnx==1.17.0
