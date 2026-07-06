ARG USERNAME=vscode

FROM debian:trixie AS base

RUN apt-get update && apt-get install -y --no-install-recommends \
    sudo \
    curl \
    wget \
    ca-certificates \
    git \
    git-lfs \
    openssh-client \
    gnupg \
    nano \
    build-essential \
    cmake \
    ninja-build \
    procps \
    htop \
    lsof \
    jq \
    && rm -rf /var/lib/apt/lists/*

ARG USERNAME
ARG USER_UID=1000
ARG USER_GID=1000

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m -s /bin/bash $USERNAME \
    && echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME


FROM varmiral/debian-vscode:trixie AS development

ARG GO_VERSION=1.26.4
ARG TARGETARCH=amd64

RUN curl -fsSL https://go.dev/dl/go${GO_VERSION}.linux-${TARGETARCH}.tar.gz -o /tmp/go.tar.gz \
    && tar -C /usr/local -xzf /tmp/go.tar.gz \
    && rm /tmp/go.tar.gz

ENV PATH=/usr/local/go/bin:$PATH

ARG USERNAME
USER $USERNAME

ENV GOPATH=/home/$USERNAME/go
ENV PATH=$GOPATH/bin:$PATH

RUN go install golang.org/x/tools/gopls@latest && \
    go install honnef.co/go/tools/cmd/staticcheck@latest && \
    go install github.com/cweill/gotests/gotests@latest && \
    go install github.com/go-delve/delve/cmd/dlv@latest

RUN mkdir -p $GOPATH/pkg/mod
