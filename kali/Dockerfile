# hadolint ignore=DL3007 # checkov:skip=CKV_DOCKER_7 # trivy:ignore:AVD-DS-0001 # [Don't use latest]: no tagged version available
FROM kalilinux/kali-rolling:latest

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=kali
ARG USER_HOME=/home/kali
ARG USER_ID=1000
ARG USER_GECOS=kali

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get upgrade -y \
    # FIXME @TL workaround for amd64 vs arm64 versions
    && if [ "$(\uname -m)" = 'aarch64' ]; then \
      SUFFIX='+b1' ; \
    else \
      SUFFIX='' ; \
    fi \
    && apt-get install --no-install-recommends -y \
      bind9-dnsutils=1:9.20.31-1 \
      curl=8.24.0~rc2-1 \
      emacs-nox=1:30.2+1-11 \
      git=1:2.53.0-1 \
      inetutils-traceroute=2:2.8-4 \
      iputils-ping=3:20250605-1+b1${SUFFIX} \
      netcat-openbsd=1.239-1 \
      nmap=7.991+dfsg-1kali1 \
      openssh-client=1:10.6p2-1 \
      openssl=3.6.5-2 \
      python3=3.14.8-1 \
      python3-pip=26.3+dfsg-1 \
      smbclient=2:4.25.2+dfsg-1 \
      tor=0.4.9.16-1 \
      wget=1.25.0-3 \
    && apt-get clean -y \
    && rm -rf /var/lib/apt/lists/*

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"
