FROM nvidia/cuda:12.9.1-cudnn-devel-ubuntu24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    python3 python3-pip python3.12-venv git wget curl \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install --break-system-packages ipykernel \
    && pip3 install --break-system-packages torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126 \
    && pip3 install --break-system-packages jupyterlab numpy pandas matplotlib scikit-learn \
    && pip3 install --break-system-packages diffusers hf-xet sentencepiece transformers accelerate