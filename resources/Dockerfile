FROM debian:trixie-slim as devops-base

ENV DOCKER_APP_USER=docker_app_user \
    DEBIAN_FRONTEND=noninteractive

RUN apt-get update

# Source - https://stackoverflow.com/a/74725280
# Posted by Amin Ya
# Retrieved 2026-07-23, License - CC BY-SA 4.0
RUN echo 'debconf debconf/frontend select Noninteractive' | debconf-set-selections

# network debug tools
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends -o=Dpkg::Use-Pty=0\
    iputils-ping bind9-dnsutils net-tools iproute2 sudo \
    curl

RUN apt-get upgrade -y \
 && apt-get autoremove -y \
 && apt-get clean

COPY scripts /opt/scripts

RUN bash -c ". /opt/scripts/tools.sh && DOCKER_APP_USER=${DOCKER_APP_USER} \
    setup_docker_dedicated_user"

RUN ln -s /etc/sudoers.d/debian_container.sudoers /opt/scripts/debian_container.sudoers
RUN chown -R ${DOCKER_APP_USER}:${DOCKER_APP_USER} /opt/scripts

USER ${DOCKER_APP_USER}

# RUN mkdir -p /opt/scripts
RUN rm $HOME/.bashrc
RUN ln -s /opt/scripts/default.bashrc $HOME/.bashrc
RUN mkdir -p "$HOME/.bashrc.d"

