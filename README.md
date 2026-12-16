<div align="center">

# Linux / RHEL — Sistemas Operativos

![RHEL](https://img.shields.io/badge/RED%20HAT-RHEL-c084fc?style=flat-square&logo=redhat&logoColor=white)
![Linux](https://img.shields.io/badge/LINUX-TERMINAL-f472b6?style=flat-square&logo=linux&logoColor=white)
![Bash](https://img.shields.io/badge/BASH-SCRIPTING-60a5fa?style=flat-square&logo=gnubash&logoColor=white)
![Infrastructure](https://img.shields.io/badge/SYSTEMS-ADMINISTRATION-8b5cf6?style=flat-square)
![Estado](https://img.shields.io/badge/ESTADO-%20COMPLETADO-fbbf24?style=flat-square)

</div>

---

## Descripción general

**Linux / RHEL — Sistemas Operativos** reúne los comandos y laboratorios documentados durante los módulos de la materia de Sistemas Operativos, centrados en **Red Hat Enterprise Linux (RHEL)**.

El contenido cubre la administración completa de un sistema Linux: gestión de usuarios y permisos, administración de paquetes y servicios, configuración de redes, almacenamiento y particiones, automatización con Bash, cloud computing, contenerización y un acercamiento a VoIP e Infraestructura como Código (IaC).

Cada práctica se documenta con los comandos utilizados, capturas de la terminal como evidencia y una explicación de lo realizado.

**Estado del proyecto: en progreso.** Las prácticas se van agregando a medida que se completan y documentan.

---

## Prácticas implementadas

| # | Práctica | Tecnologías y alcance |
|:--:|---|---|
| 00 | [Instalación de RHEL 8/9](./00-instalacion-rhel) | Instalación de Red Hat Enterprise Linux 8.9 en VMware Workstation Pro 17. |
| 01 | [Administración de usuarios y permisos](./01-user-group-management) | Creación y gestión de usuarios y grupos en RHEL, privilegios de `sudo` vía `/etc/sudoers`, eliminación y administración de contraseñas. |
| 02 | [Gestión de paquetes y servicios](./02-package-service-management) | Administración de paquetes y gestión de servicios con `systemctl` en RHEL. |
| 03 | [Redes en Linux](./03-linux-networking) | Configuración y diagnóstico de redes: interfaces, direccionamiento IP, rutas y herramientas de diagnóstico. |
| 04 | [Almacenamiento y particiones](./04-storage-partitions) | Gestión de discos, particiones, sistemas de archivos y puntos de montaje. |
| 05 | [Scripting en Bash](./05-bash-scripting) | Automatización de tareas administrativas mediante scripts de Bash. |
| 06 | [Endurecimiento de SSH, contraseñas y firewall](./07-ssh-password-firewall-hardening) | Restricción del acceso root por SSH, timeout por inactividad, política de contraseñas, expiración y firewall con firewalld. |
| 07 | [OpenSCAP: PCI-DSS con OpenSCAP y Nessus](./07-openscap-nessus-pcidss) | Auditoría de cumplimiento PCI-DSS con OpenSCAP/SCAP Workbench, verificación cruzada con Nessus, y remediación automática y manual de vulnerabilidades en RHEL. |
| 08 | [Administración de tareas con cron y at](./08-task-scheduling-cron-at) | Tareas recurrentes con crontab (sistema y usuario) y tareas de ejecución única con at. |
| 09 | [Menú GRUB2 y recuperación de contraseña de root](./09-grub2-root-password-recovery) | Personalización del timeout de GRUB2 y recuperación de la contraseña de root con rd.break y SELinux autorelabel. |
| 10 | [Servidor de correo SMTP con Postfix](./10-postfix-smtp-mail-server) | Postfix como MTA, configurado como relay autenticado hacia Gmail con STARTTLS y SASL. |
| 11 | [Servidor de impresión CUPS compartido con Windows](./11-cups-print-server) | CUPS con acceso administrativo restringido por IP, impresora PDF virtual compartida y conexión desde un cliente Windows. |
| 12 | [Clúster de alta disponibilidad con Pacemaker y PCS](./12-pacemaker-high-availability-cluster) | Clúster de dos nodos con Pacemaker/PCS y una IP virtual flotante, con prueba de conmutación por error. |
| 13 | [Clúster de alta disponibilidad HTTP con keepalived](./13-keepalived-http-high-availability) | Apache en dos nodos con IP virtual VRRP gestionada por keepalived, con prueba de conmutación por error. |
| 14 | [Cifrado de archivos con GPG](./14-gpg-file-encryption) | Cifrado y descifrado simétrico de archivos con GPG2 en RHEL. |
| 15 | [Control de tráfico con iptables y firewalld](./15-iptables-firewalld) | Permitir y bloquear HTTP, FTP y SSH con iptables y con firewalld, y diferencias entre ambos enfoques. |
| 16 | [Detección de intrusos con Snort 3 (IDS)](./16-snort-ids) | Compilación de Snort 3 desde el código fuente, reglas personalizadas para ICMP, FTP, SSH y HTTP, y detección en tiempo real. |
| 17 | [Autenticación de dos factores en SSH con Google Authenticator](./17-ssh-2fa-google-authenticator) | 2FA con TOTP mediante el módulo PAM de Google Authenticator, sshd y contextos SELinux. |
| 18 | [Compartir archivos entre Linux con NFS](./18-nfs-file-sharing) | Servidor NFS en RHEL con directorio exportado, cliente con montaje manual y permanente en /etc/fstab. |
| 19 | [Servidor de archivos compatible con Windows con Samba](./19-samba-fileserver) | Recurso compartido SMB en RHEL con autenticación por usuario, acceso desde Windows como unidad de red y verificación de cambios. |
| 20 | [Controlador de dominio Active Directory con Samba](./20-samba-active-directory-dc) | Samba 4.16 compilado desde el código fuente como DC de Active Directory, con DNS interno, Kerberos y un cliente Windows unido al dominio. |
| 21 | [Docker y servidor web Nginx en un contenedor](./21-docker-nginx) | Instalación de Docker Engine desde el repositorio oficial y despliegue de Nginx con un volumen montado. |
| 22 | [Administración de contenedores con Portainer](./22-docker-portainer) | Portainer CE sobre Docker, conexión de un entorno mediante el agente y control gráfico de contenedores. |
| 23 | [Despliegue de WordPress con Docker Compose](./23-docker-compose-wordpress) | WordPress y MySQL definidos en un archivo docker-compose.yml, con volúmenes persistentes y red interna. |
| 24 | [Administración web de RHEL con Webmin](./24-webmin-web-administration) | Instalación de Webmin y gestión de usuarios, servicios, red, archivos, paquetes y procesos desde el navegador. |
| 25 | [Terraform: VM en DigitalOcean](./25-terraform-digitalocean-droplet) | Infraestructura como código con Terraform: despliegue de un Droplet en DigitalOcean desde un servidor RHEL. |
| 26 | [Ansible como controlador de clientes Linux y Windows](./26-ansible-controller-windows-linux) | Ansible en RHEL con inventario para un cliente Linux (SSH) y uno Windows (WinRM), y prueba con ping y win_ping. |
| 27 | [Comandos ad-hoc con Ansible](./27-ansible-adhoc-commands) | Reinicio de un cliente Linux y copia de un archivo en Windows con comandos ad-hoc de Ansible. |
| 28 | [Playbooks de Ansible: Notepad++ y NGINX](./28-ansible-playbooks) | Playbooks YAML para instalar Notepad++ en Windows y NGINX en Linux desde el nodo de control. |
| 29 | [Central telefónica IP con Issabel PBX y Linphone](./29-issabel-voip-pbx) | Issabel (Asterisk) en un Droplet de DigitalOcean con Rocky Linux 8, extensiones SIP y llamada con Linphone. |

---

## Demostraciones y evidencias

Los siguientes enlaces permiten acceder directamente a las demostraciones en video de las prácticas disponibles.

| Práctica | Demostración |
|---|---|
| 00 · Instalación de RHEL 8/9 | [Ver en YouTube](https://www.youtube.com/watch?v=t4zoJVHjXYU&list=PLIJEt4hLYnOVlwzFyi3vGdJAej-IfKZvR&index=4) |
| 01 · Administración de usuarios y permisos | [Ver en YouTube](https://www.youtube.com/watch?v=8s3UGKai9P4&list=PLIJEt4hLYnOUAQxFim_nNNvPqBw8Z8VKT) |
| 02 · Antivirus ClamAV | [Ver en YouTube](https://www.youtube.com/watch?v=WTApO2vpP38) |
| 03 · Redes en Linux | [Ver en YouTube](https://www.youtube.com/watch?v=9R5Tt0qDLMA&list=PLIJEt4hLYnOVlwzFyi3vGdJAej-IfKZvR&index=3) |
| 04 · Control de disco duro y formato de particiones | [Ver en YouTube](https://youtu.be/qBTXrDCUGyA?si=CClQ2TB8IOYIrWko) |
| 05 · Shell scripting en RHEL | [Ver en YouTube](https://youtu.be/tqTEK_8BLtw?si=bVdSzhUc_f9xA5qg) |
| 06 · Endurecimiento de SSH, contraseñas y firewall | [Ver en YouTube](https://www.youtube.com/watch?v=NtuHPQcl41I) |
| 07 · OpenSCAP: PCI-DSS con OpenSCAP y Nessus | [Ver en YouTube](https://www.youtube.com/watch?v=XeZdCIBIb3E) |
| 08 · Administración de tareas | [Ver en YouTube](https://youtu.be/2ZoS2iJxqyo?si=N9wza7K4ILz9_Udo) |
| 09 · Menú GRUB2: Recuperación de contraseña root | [Ver en YouTube](https://youtu.be/f0H1MRPCkRI?si=Nhs-LIlB_GsllqtC) |
| 10 · Servidor de correos: SMTP Postfix | [Ver en YouTube](https://youtu.be/rgF19a42Zsk?si=pizRTHsgL_GeB1_n) |
| 11 · Servidor de impresión: CUPS en RHEL | [Ver en YouTube](https://youtu.be/lpj8E2lvS-8?si=FWTTZuWbZYNv0Bhv) |
| 12 · Clúster de alta disponibilidad con Pacemaker y PCS | [Ver en YouTube](https://www.youtube.com/watch?v=RLBTWSW_8RM&list=PLIJEt4hLYnOVz-2-LYxB4AvbZ1uhmkkcM&index=2) |
| 13 · Clúster de alta disponibilidad HTTP con keepalived | [Ver en YouTube](https://youtu.be/nfFdH22lkGo?si=m2CmajhCpSDIFEJG) |
| 14 · Cifrado de archivos con GPG | [Ver en YouTube](https://www.youtube.com/watch?v=uiblI8cKXT0&list=PLIJEt4hLYnOXYtfF8MnxM5sMboz-KI20D&index=4) |
| 15 · Control de tráfico con iptables y firewalld | [Ver en YouTube](https://www.youtube.com/watch?v=YKF_xFRcbp4&list=PLIJEt4hLYnOXYtfF8MnxM5sMboz-KI20D&index=3) |
| 16 · Detección de intrusos con Snort 3 (IDS) | [Ver en YouTube](https://youtu.be/ByXoL5YEQG8?si=PNLeWr4usH0o8ycU) |
| 17 · Autenticación de dos factores en SSH con Google Authenticator | [Ver en YouTube](https://www.youtube.com/watch?v=ooAtZRofuto&list=PLIJEt4hLYnOXYtfF8MnxM5sMboz-KI20D) |
| 18 · Compartir archivos entre Linux con NFS | [Ver en YouTube](https://www.youtube.com/watch?v=uB2a7cCQl5A) |
| 19 · Servidor de archivos compatible con Windows con Samba | [Ver en YouTube](https://www.youtube.com/watch?v=jjoOv4EGQgc) |
| 20 · Controlador de dominio Active Directory con Samba | [Ver en YouTube](https://www.youtube.com/watch?v=fUXbHzmvjdM) |
| 21 · Docker y servidor web Nginx en un contenedor | [Ver en YouTube](https://www.youtube.com/watch?v=u8yiPQjEThI) |
| 22 · Administración de contenedores con Portainer | [Ver en YouTube](https://www.youtube.com/watch?v=k6j5S9PXwLk) |
| 23 · Despliegue de WordPress con Docker Compose | [Ver en YouTube](https://www.youtube.com/watch?v=Pe-R_S0-n98) |
| 24 · Administración web de RHEL con Webmin | [Ver en YouTube](https://www.youtube.com/watch?v=MzA-sE3CvR0) |
| 25 · Terraform: VM en DigitalOcean | [Ver en YouTube](https://www.youtube.com/watch?v=56nIlibxI9o&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE&index=4) |
| 26 · Ansible como controlador de clientes Linux y Windows | [Ver en YouTube](https://www.youtube.com/watch?v=sSmjboHNG0A&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE&index=3) |
| 27 · Comandos ad-hoc con Ansible | [Ver en YouTube](https://www.youtube.com/watch?v=V8wAL_OCT8A&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE&index=2) |
| 28 · Playbooks de Ansible: Notepad++ y NGINX | [Ver en YouTube](https://www.youtube.com/watch?v=KhOo9YQ8RZ0&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE) |

Para las demás demostraciones, se pueden encontrar en la sección correspondiente de este repositorio, debido a que son más de 30 videos.

---

## Entorno

| Elemento | Valor |
|---|---|
| Distribución | RHEL (Red Hat Enterprise Linux) |
| Acceso | Terminal local |

> [!NOTE]
> Todas las prácticas se realizaron en un entorno aislado de laboratorio, con fines educativos.

---

## Estructura del repositorio

```text
linux-rhel-sistemas-operativos/
├── 00-instalacion-rhel/
├── 01-user-group-management/
├── 02-package-service-management/
├── 03-linux-networking/
├── 04-storage-partitions/
├── 05-bash-scripting/
├── 06-ssh-password-firewall-hardening
├── 07-openscap-nessus-pcidss/
├── 08-task-scheduling-cron-at/
├── 09-grub2-root-password-recovery/
├── 10-postfix-smtp-mail-server/
├── 11-cups-print-server/
├── 12-pacemaker-high-availability-cluster/
├── 13-keepalived-http-high-availability/
├── 14-gpg-file-encryption/
├── 15-iptables-firewalld/
├── 16-snort-ids/
├── 17-ssh-2fa-google-authenticator/
├── 18-nfs-file-sharing/
├── 19-samba-fileserver/
├── 20-samba-active-directory-dc/
├── 21-docker-nginx/
├── 22-docker-portainer/
├── 23-docker-compose-wordpress/
├── 24-webmin-web-administration/
├── 25-terraform-digitalocean-droplet/
├── 26-ansible-controller-windows-linux/
├── 27-ansible-adhoc-commands/
├── 28-ansible-playbooks/
├── 29-issabel-voip-pbx/
├── LICENSE
└── README.md
```

Cada carpeta contiene un `README.md` con el objetivo, el entorno, el procedimiento, las evidencias y lo aprendido en la práctica.

---

## Conclusión

Linux / RHEL — Sistemas Operativos reúne el trabajo práctico realizado sobre administración de sistemas Linux, desde la gestión de usuarios y permisos hasta la automatización y la infraestructura como código.

La documentación registra los comandos utilizados, las decisiones técnicas y las evidencias obtenidas en la terminal. El resultado es un repositorio de referencia para revisar los procedimientos realizados y demostrar experiencia práctica con administración de sistemas Linux.

---

## Licencia

Este proyecto se distribuye bajo la [licencia MIT](./LICENSE).

---

## 👨‍💻 Autor

**Neury Jorge Montero Mejía**

*Estudiante de Tecnólogo en Seguridad Informática*

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-NEURY%20MONTERO-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/neuryjmm)
[![GitHub](https://img.shields.io/badge/GITHUB-NEURYJMM-111111?style=flat-square&logo=github&logoColor=white)](https://github.com/NeuryJMM)

---
