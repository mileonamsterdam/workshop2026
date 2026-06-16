FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      openssh-server git python3 python3-pip python-is-python3 python3.10-venv curl sudo ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# prepare sshd and user
RUN mkdir /var/run/sshd && \
    useradd -m -s /bin/bash dev && \
    echo 'dev:dev' | chpasswd && \
    adduser dev sudo && \
    # enable password authentication
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config || true && \
    sed -i 's/PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config || true && \
    sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config || true && \
    echo 'PasswordAuthentication yes' >> /etc/ssh/sshd_config
RUN mkdir -p /home/dev/workspace && \
    mkdir -p /home/dev/.cache && \
    mkdir -p /home/dev/.vscode-server && \
    chown -R dev:dev /home/dev
EXPOSE 22

CMD ["/usr/sbin/sshd","-D"]