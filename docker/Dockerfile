FROM ubuntu:22.04

# Evitar preguntas interactivas
ENV DEBIAN_FRONTEND=noninteractive

# Actualizar paquetes e instalar SSH + sudo
RUN apt update && apt install -y openssh-server sudo

# Crear usuario ansible con contraseña "ansible"
RUN useradd -m -s /bin/bash ansible && \
    echo "ansible:ansible" | chpasswd

# Añadir permisos sudo sin password
RUN echo "ansible ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# Crear carpeta necesaria para SSH
RUN mkdir /var/run/sshd

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]