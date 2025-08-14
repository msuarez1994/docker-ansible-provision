# Ansible Docker Provisioning

Este proyecto utiliza Ansible para instalar Docker en servidores Ubuntu de forma automatizada.

## Descripción

El playbook `docker-ubuntu.yml` configura un servidor Ubuntu con Docker Engine y todas las herramientas necesarias:
- Instala Docker CE, Docker CLI y containerd
- Configura el repositorio oficial de Docker
- Añade el usuario al grupo docker
- Configura el daemon de Docker con mejores prácticas

## Requisitos

- Ansible instalado en la máquina local
- Acceso SSH al servidor objetivo
- Usuario con privilegios sudo en el servidor

## Configuración

1. **Editar inventario**: Modifica `hosts.ini` con la IP y usuario de tu servidor:
   ```ini
   [docker_hosts]
   tu-servidor ansible_host=IP_DEL_SERVIDOR ansible_user=TU_USUARIO
   ```

2. **Verificar conectividad**:
   ```bash
   ansible -i hosts.ini docker_hosts -m ping
   ```

## Ejecución

Para ejecutar el playbook:

```bash
ansible-playbook -i hosts.ini docker-ubuntu.yml
```

Para ejecutar con contraseña sudo:
```bash
ansible-playbook -i hosts.ini docker-ubuntu.yml --ask-become-pass
```

## Después de la instalación

1. Reinicia la sesión SSH o reloguéate para que los cambios de grupo surtan efecto
2. Verifica la instalación:
   ```bash
   docker --version
   docker run hello-world
   ```

## Notas

- El usuario configurado se añadirá al grupo `docker` para usar Docker sin sudo
- Se configura un daemon optimizado con `systemd` como cgroup driver
- Compatible con arquitecturas amd64 y arm64