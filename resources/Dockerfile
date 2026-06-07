FROM debian:trixie-slim as devops-base

COPY scripts/* /opt/scripts

ARG DEBIAN_FRONTEND=noninteractive

ENV VIRTUAL_ENV=/opt/python/venv \
    APP_USER=app \
    TZ=Europe/Paris

# Create a dedicated user
RUN useradd -ms /bin/bash ${APP_USER}

USER root:root

RUN apt update

ENTRYPOINT [ "/usr/bin/bash" ]
