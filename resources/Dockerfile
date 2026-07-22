FROM debian:trixie-slim as devops-base

ENV DOCKER_APP_USER=docker_app_user \
    DEBIAN_FRONTEND=noninteractive

# network debug tools
RUN apt-get update
RUN apt-get install -y --no-install-recommends \
    iputils-ping bind9-dnsutils net-tools iproute2 sudo

COPY scripts /opt/scripts

RUN ln -s /etc/sudoers.d/docker.sudoers /opt/scripts/docker.sudoers

RUN bash -c ". /opt/scripts/tools.sh && DOCKER_APP_USER=${DOCKER_APP_USER} \
    setup_docker_dedicated_user"

USER ${DOCKER_APP_USER}

