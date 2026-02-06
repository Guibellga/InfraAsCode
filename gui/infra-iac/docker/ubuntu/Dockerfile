FROM ubuntu:22.04

RUN apt-get update && \
    apt-get install -y python3 openssh-server sudo && \
    mkdir /var/run/sshd

# Permitir login por senha no SSH
RUN sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config

# Criar usuário ansible
RUN useradd -m ansible && echo "ansible:ansible" | chpasswd && \
    usermod -aG sudo ansible && \
    echo "ansible ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]
