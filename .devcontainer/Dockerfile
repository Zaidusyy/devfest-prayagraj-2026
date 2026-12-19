FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04
RUN apt-get update && apt-get install -y --no-install-recommends curl git unzip xz-utils zip libglu1-mesa ca-certificates && rm -rf /var/lib/apt/lists/*
USER vscode
RUN git clone --depth 1 --branch 3.47.2 https://github.com/flutter/flutter.git /home/vscode/flutter
ENV PATH="/home/vscode/flutter/bin:${PATH}"
RUN flutter config --no-analytics --enable-web && flutter precache --web
