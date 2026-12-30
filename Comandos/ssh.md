# SSH

SSH (Secure Shell) es un protocolo de red criptográfico que permite conectarse y administrar servidores o equipos remotos de forma cifrada.

## Usos

- **Acceso remoto por terminal:** ejecutar comandos en servidores Linux, Unix, routers o Windows.
- **Transferencia segura de archivos:** copiar o sincronizar archivos con SCP o SFTP.
- **Túneles y reenvío de puertos:** proteger el tráfico de otras aplicaciones o exponer servicios de forma controlada.
- **Automatización y código:** autenticar despliegues, repositorios Git o herramientas como Ansible.

## Ejemplos

Conectarse:

```bash
ssh usuario@host
```

Conectarse si usa otro puerto:

```bash
ssh -p 2222 usuario@host
```

Conectar con llave privada:

```bash
ssh -i ~/.ssh/id_ed25519 usuario@host
```
