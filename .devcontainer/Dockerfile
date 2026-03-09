FROM mcr.microsoft.com/devcontainers/base:ubuntu-22.04

# C++ 開発に必要なパッケージをインストール
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    gdb \
    cppcheck \
    clang-format \
    && apt-get clean && rm -rf /var/lib/apt/lists/*