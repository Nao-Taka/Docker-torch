# CUDA 12.8 + Python 3.11 環境
# nvidia/以下のcuda~から、Docker hubから探してくるといいでしょう
FROM nvcr.io/nvidia/cuda:12.8.0-cudnn-runtime-ubuntu22.04


# タイムゾーンの選択を自動化する
ENV DEBIAN_FRONTEND=noninteractive
RUN ln -fs /usr/share/zoneinfo/Asia/Tokyo /etc/localtime && echo "Asia/Tokyo" > /etc/timezone

# 必要なツールをインストール
# 比較的新しいバージョンのPythonはaptの公式のライブラリに存在しません
# なので新しいPythonが必要な場合はそれがあるディストリビューションからとってきます
# セキュリティ上の問題がある場合は自力でコンパイルすことになるかと思います
RUN apt-get update && apt-get install -y \
    software-properties-common \
    wget \
    git \
    build-essential \
    curl \
    sudo \
    python3.11 \
    python3.11-venv \
    python3.11-dev \
    python3-pip \
    libx11-dev \
    libxext-dev \
    libxrender-dev \
    python3-pil \
    python3-tk \
    python3-pil.imagetk \
    tk-dev \
    x11-apps \
    xvfb \
    && rm -rf /var/lib/apt/lists/*


# ---- user ----
ARG USERNAME=ubuntu
ARG USER_UID=1000
ARG USER_GID=1000

RUN groupadd -g $USER_GID $USERNAME \
 && useradd -m -u $USER_UID -g $USER_GID -s /bin/bash $USERNAME \
 && usermod -aG sudo $USERNAME \
 && mkdir -p /etc/sudoers.d \
 && echo "%sudo ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
 && chmod 0440 /etc/sudoers.d/$USERNAME


USER $USERNAME
WORKDIR /workspace/src

# Pythonのシンボリックリンクを作成
# インストールしたPythonのバージョンと同じものを
# RUN ln -s $(which python3.11) /usr/bin/python

# pipのインストール（distutils なしで問題なく動作する方法）
# RUN curl -sSL https://bootstrap.pypa.io/get-pip.py | python

#requirements.txtをコンテナ内にコピーする
COPY requirements.txt ./

# 必要なPythonライブラリをインストール
#RUN pip install --upgrade --break-system-packages pip
#RUN pip install --no-cache-dir -r --break-system-packages requirements.txt
# RUN pip install numpy
#RUN mkdir /workspace/src/testDir
#RUN cd / && ls
# RUN python3 -m venv /workspace/src/venv \
#     && /workspace/src/venv/bin/pip install --upgrade pip \
#     && /workspace/src/venv/bin/pip install --no-cache-dir -r requirements.txt

RUN python3.11 -m venv /home/$USERNAME/venv \
 && /home/$USERNAME/venv/bin/pip install --upgrade pip \
 && /home/$USERNAME/venv/bin/pip install --no-cache-dir -r requirements.txt

ENV PATH=/home/$USERNAME/venv/bin:$PATH
RUN echo 'source /home/'"$USERNAME"'/venv/bin/activate' >> /home/$USERNAME/.bashrc

#RUN python3.11 -m venv /workspace/src/venv \
#    && /workspace/src/venv/bin/pip install --upgrade pip \
#    && /workspace/src/venv/bin/pip install --no-cache-dir -r requirements.txt
#仮想環境の有効化
# CMD ["./venv/bin/python"]

# torchtext は依存関係なしで（--no-deps）
# RUN pip install --no-deps torchtext==0.17.1

#Bashを開くたびに仮想環境を活性化するようにする
# RUN echo 'source /root/venv/bin/activate' >> /root/.bashrc


# ENV PATH=/home/$USERNAME/venv/bin:$PATH

# Gitの設定を行う
RUN git config --global core.editor 'code --wait'


#sixelの設定
USER root
RUN cd /tmp &&\
    git clone https://github.com/saitoha/libsixel.git &&\
    cd libsixel &&\
    git checkout v1.8.7 &&\
    ./configure &&\
    make &&\
    make install &&\
    cd python &&\
    /home/$USERNAME/venv/bin/python setup.py install &&\
    cd /
    # git checkout develop &&\
    #./configure --disable-python &&\

COPY sixel.py /home/$USERNAME/venv/lib/python3.11/site-packages/sixel.py

ENV LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

#ClaudeとUV
USER ubuntu

RUN curl -Ls https://astral.sh/uv/install.sh | bash \
 && curl -fsSL https://claude.ai/install.sh | bash

ENV PATH="/home/ubuntu/.local/bin:${PATH}"