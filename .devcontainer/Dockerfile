FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive

# Base utilities and build tooling
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    software-properties-common \
    git \
    make \
    cmake \
    ninja-build \
    pkg-config \
    python3 \
    zip \
    unzip \
    xz-utils \
    tar \
    openjdk-17-jdk \
    usbutils \
    && rm -rf /var/lib/apt/lists/*

# GCC 16
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc-16 \
    g++-16 \
    && rm -rf /var/lib/apt/lists/* \
    && update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-16 100 \
    && update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-16 100

# CLANG 23
RUN curl -fsSL https://apt.llvm.org/llvm.sh -o /tmp/llvm.sh \
    && chmod +x /tmp/llvm.sh \
    && /tmp/llvm.sh 23 \
    && apt-get install -y --no-install-recommends \
    clang-23 \
    clang-format-23 \
    clang-tidy-23 \
    clangd-23 \
    lld-23 \
    && rm -rf /var/lib/apt/lists/* \
    && update-alternatives --install /usr/bin/clang clang /usr/bin/clang-23 100\
    && update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-23 100 \
    && update-alternatives --install /usr/bin/clang-format clang-format /usr/bin/clang-format-23 100 \
    && update-alternatives --install /usr/bin/clang-tidy clang-tidy /usr/bin/clang-tidy-23 100 \
    && update-alternatives --install /usr/bin/clangd clangd /usr/bin/clangd-23 100\
    && update-alternatives --install /usr/bin/lld lld /usr/bin/lld-23 100 \
    && update-alternatives --install /usr/bin/run-clang-tidy run-clang-tidy /usr/bin/run-clang-tidy-23 100\
    && update-alternatives --install /usr/bin/clang-tidy-diff clang-tidy-diff /usr/bin/clang-tidy-diff-23.py 100