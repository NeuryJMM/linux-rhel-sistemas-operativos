[← Volver al laboratorio](../README.md)

# 26 · Ansible como controlador de clientes Linux y Windows

![RHEL](https://img.shields.io/badge/Red%20Hat-RHEL-c084fc?style=flat-square&logo=redhat&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Automatizaci%C3%B3n-f472b6?style=flat-square&logo=ansible&logoColor=white)
![WinRM](https://img.shields.io/badge/WinRM-Windows-60a5fa?style=flat-square&logo=windows&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Completado-34d399?style=flat-square)

Instalación y configuración de **Ansible** en un servidor RHEL que actúa como **nodo de control**, para administrar de forma automatizada dos máquinas cliente: una **Linux** (conectada por **SSH**) y una **Windows** (conectada por **WinRM**).

## Objetivo

Preparar el nodo de control, los clientes y el inventario, y comprobar que Ansible se comunica con ambos sistemas operativos mediante los módulos `ping` y `win_ping`.

## Entorno

| Elemento | Valor |
|---|---|
| Nodo de control | Servidor RHEL (Red Hat Enterprise Linux) con Ansible |
| Cliente Linux | VM en DigitalOcean (la creada en la [práctica 26](../26-terraform-digitalocean-droplet)) |
| Cliente Windows | Windows 10, máquina virtual local |
| Conexión a Linux | SSH con llave pública, usuario `ansible` |
| Conexión a Windows | WinRM sobre HTTP (puerto `5985`), usuario `ansible` |
| Inventario | `/etc/ansible/hosts` |

> [!NOTE]
> **Cómo funciona Ansible.** Ansible es una herramienta de automatización **sin agente**: no hace falta instalar nada en los clientes. El nodo de control se conecta a ellos (por SSH en Linux, por WinRM en Windows), ejecuta pequeñas tareas llamadas **módulos** y retira lo que usó. Las tareas se describen de forma declarativa, y los equipos se agrupan en un **inventario**.

> [!WARNING]
> **Esta configuración de Windows es solo para laboratorio.** Habilita la autenticación **Basic** y permite tráfico **sin cifrar** por WinRM, de modo que el usuario y la contraseña de `ansible` viajan en claro por la red. Además, la contraseña se escribe en texto plano en el inventario. Las [secciones de seguridad](#cómo-endurecerlo-para-un-entorno-real) explican cómo hacerlo de forma segura.

## Índice

- [Parte A: Instalar Ansible en el nodo de control](#parte-a-instalar-ansible-en-el-nodo-de-control)
- [Parte B: Preparar el cliente Linux](#parte-b-preparar-el-cliente-linux)
- [Parte C: Preparar el cliente Windows](#parte-c-preparar-el-cliente-windows)
- [Parte D: Crear el inventario](#parte-d-crear-el-inventario)
- [Parte E: Probar la conectividad](#parte-e-probar-la-conectividad)
- [Cómo endurecerlo para un entorno real](#cómo-endurecerlo-para-un-entorno-real)
- [Demostración en video](#demostración-en-video)
- [Referencia de comandos](#referencia-de-comandos)
- [Solución de problemas frecuentes](#solución-de-problemas-frecuentes)

---

## Parte A: Instalar Ansible en el nodo de control

**1.** Habilitamos el repositorio EPEL e instalamos Ansible:

```bash
sudo dnf install epel-release -y
sudo dnf install ansible -y
```

**2.** Instalamos `pywinrm`, la biblioteca de Python que permite a Ansible comunicarse con Windows por WinRM:

```bash
sudo pip3 install pywinrm
```

Si no existe `pip3`, se instala antes:

```bash
sudo dnf install python3-pip -y
```

**3.** Verificamos la instalación:

```bash
ansible --version
```

> [!TIP]
> `sudo pip3 install` instala el paquete **en todo el sistema**, mezclándolo con los de `dnf`, lo que puede causar conflictos de versiones. Una alternativa más limpia es instalar `pywinrm` dentro de un entorno virtual de Python, o desde un paquete del sistema si el repositorio lo ofrece.

---

## Parte B: Preparar el cliente Linux

Estos pasos se ejecutan **en la máquina cliente Linux** (la de DigitalOcean), salvo donde se indica.

**1.** Creamos un usuario dedicado para Ansible, con contraseña y permisos de administrador:

```bash
sudo useradd -m ansible
sudo passwd ansible
sudo usermod -aG wheel ansible
```

> [!IMPORTANT]
> El grupo `wheel` es el grupo de administradores de **RHEL y derivadas**. En **Ubuntu**, que es la imagen del Droplet de la [práctica 26](../26-terraform-digitalocean-droplet) (`ubuntu-22-04-x64`), ese grupo no existe por defecto: el equivalente se llama `sudo`. Si el comando falla con *"group 'wheel' does not exist"*, se usa `sudo usermod -aG sudo ansible`. En este caso el paso siguiente (permiso de `sudo` mediante `sudoers.d`) ya concede los privilegios, por lo que el grupo no es indispensable.

**2.** (Opcional) Permitimos que el usuario `ansible` use `sudo` **sin pedir contraseña**, algo que Ansible necesita para ejecutar tareas con privilegios de forma automática:

```bash
echo 'ansible ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/ansible
```

> [!WARNING]
> `NOPASSWD:ALL` hace que quien controle la cuenta `ansible` (o su llave SSH) tenga acceso de `root` completo, sin ninguna contraseña de por medio. Es la configuración habitual en automatización, pero obliga a proteger muy bien esa llave. Tras crear el archivo, conviene dejarle los permisos que `sudo` espera y validarlo:
>
> ```bash
> sudo chmod 440 /etc/sudoers.d/ansible
> sudo visudo -cf /etc/sudoers.d/ansible
> ```

**3.** **En el nodo de control**, mostramos la llave pública (si no existe, se crea con `ssh-keygen`) y la copiamos al cliente Linux:

```bash
cat ~/.ssh/id_rsa.pub
ssh-copy-id ansible@IP_DEL_CLIENTE_LINUX
```

Se reemplaza `IP_DEL_CLIENTE_LINUX` por la IP pública del Droplet.

**4.** Si `ssh-copy-id` responde con *acceso denegado*, se crea a mano el directorio y el archivo de llaves autorizadas **en el cliente** y se pega ahí la llave pública:

```bash
sudo mkdir -p /home/ansible/.ssh
sudo nano /home/ansible/.ssh/authorized_keys
```

Y se ajustan propietario y permisos (SSH rechaza las llaves si los permisos son demasiado abiertos):

```bash
sudo chown -R ansible:ansible /home/ansible/.ssh
sudo chmod 700 /home/ansible/.ssh
sudo chmod 600 /home/ansible/.ssh/authorized_keys
```

> [!NOTE]
> `ssh-copy-id` necesita conectarse **con contraseña** para copiar la llave. Si el servidor SSH tiene la autenticación por contraseña deshabilitada, el comando falla con *acceso denegado*, y de ahí la alternativa manual. Es una configuración frecuente en imágenes de servidores en la nube, que suelen traer solo la autenticación por llave.

**5.** Verificamos en `/etc/ssh/sshd_config` del cliente que el servicio acepte autenticación por llave:

```text
PubkeyAuthentication yes
PasswordAuthentication yes
```

**6.** Reiniciamos el servicio SSH:

```bash
sudo systemctl restart sshd
```

---

## Parte C: Preparar el cliente Windows

Estos pasos se ejecutan **en la máquina Windows 10**.

**1.** Creamos un usuario para Ansible: **Configuración → Cuentas → Otros usuarios → Agregar otra persona a este equipo → No tengo los datos de inicio de sesión de esta persona → Agregar un usuario sin cuenta Microsoft**.

**2.** Le asignamos el nombre `ansible` y una contraseña, y después cambiamos el tipo de cuenta a **Administrador**.

**3.** Cambiamos el perfil de la red a **Privado**: **Configuración → Red e Internet → Ethernet → Perfil de red → Privado**.

> [!NOTE]
> Con el perfil **Público**, Windows restringe la regla del firewall de WinRM a la red local y `winrm quickconfig` puede negarse a continuar. Pasar a **Privado** evita ese bloqueo.

**4.** Comprobamos que el servicio **Administración remota de Windows (WS-Management)** esté en ejecución y en inicio automático: `Win + R` → `services.msc` → ese servicio → **Tipo de inicio: Automático** → **Estado del servicio: En ejecución** (con **Iniciar**, si hace falta).

**5.** Abrimos **PowerShell como administrador** y configuramos WinRM:

```powershell
winrm quickconfig
winrm set winrm/config/service/auth '@{Basic="true"}'
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
winrm set winrm/config/listener?Address=*+Transport=HTTP '@{Port="5985"}'

Set-Item -Path WSMan:\localhost\Service\AllowUnencrypted -Value $true
Set-Item -Path WSMan:\localhost\Service\Auth\Basic -Value $true
```

| Comando | Qué hace |
|---|---|
| `winrm quickconfig` | Activa el servicio, crea el *listener* HTTP en el puerto 5985 y abre la excepción del firewall |
| `auth '@{Basic="true"}'` | Habilita la autenticación **Basic** (usuario y contraseña) |
| `AllowUnencrypted="true"` | Permite el tráfico WinRM **sin cifrar** |
| `listener ... '@{Port="5985"}'` | Fija el puerto del *listener* HTTP (ya es 5985 por defecto) |
| `Set-Item ...` (dos líneas) | Repiten, con PowerShell, los dos ajustes de autenticación y cifrado anteriores |

> [!NOTE]
> Las dos últimas líneas de PowerShell hacen lo mismo que los dos comandos `winrm set ...auth` y `...AllowUnencrypted` anteriores, y la del puerto confirma el valor por defecto. No hay ningún problema en ejecutarlas todas, pero con las primeras alcanza.

---

## Parte D: Crear el inventario

**1.** En el nodo de control, editamos el inventario de Ansible:

```bash
sudo nano /etc/ansible/hosts
```

**2.** Contenido (reemplazando IP y contraseña):

```ini
[linux]
cliente1 ansible_host=IP_DEL_CLIENTE_LINUX ansible_user=ansible ansible_ssh_private_key_file=~/.ssh/id_rsa ansible_become=true ansible_become_method=sudo

[win]
cliente2 ansible_host=IP_DEL_CLIENTE_WINDOWS ansible_user=ansible ansible_password=TU_CONTRASEÑA ansible_connection=winrm ansible_winrm_transport=basic ansible_port=5985 ansible_winrm_server_cert_validation=ignore
```

| Variable | Significado |
|---|---|
| `[linux]` / `[win]` | Grupos de equipos del inventario |
| `ansible_host` | Dirección IP real del equipo |
| `ansible_user` | Usuario con el que se conecta |
| `ansible_ssh_private_key_file` | Llave privada para autenticarse por SSH |
| `ansible_become=true` | Ejecuta las tareas con privilegios elevados (`sudo`) |
| `ansible_connection=winrm` | Usa WinRM, en vez de SSH, para este equipo |
| `ansible_winrm_transport=basic` | Autenticación Basic de WinRM |
| `ansible_port=5985` | Puerto HTTP de WinRM |
| `ansible_winrm_server_cert_validation=ignore` | No valida el certificado (solo tiene efecto con HTTPS) |

> [!CAUTION]
> `ansible_password=TU_CONTRASEÑA` deja la contraseña de Windows **en texto plano** dentro de `/etc/ansible/hosts`. Cualquier usuario que pueda leer ese archivo la ve. La contraseña real no debe aparecer jamás en un repositorio, una captura o este README. La sección siguiente explica cómo protegerla con **Ansible Vault**.

---

## Parte E: Probar la conectividad

**1.** Probamos el grupo Linux con el módulo `ping` (que comprueba la conexión SSH y que Python esté disponible en el cliente):

```bash
ansible linux -m ping
```

**2.** Probamos el grupo Windows con el módulo equivalente, `win_ping`:

```bash
ansible win -m win_ping
```

**3.** Con una configuración correcta, cada equipo responde con `SUCCESS` y el mensaje `pong`:

```text
cliente1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

> [!NOTE]
> Este módulo `ping` **no es un ping de red (ICMP)**: Ansible se conecta realmente al cliente, ejecuta un pequeño script y comprueba que responde. Por eso `pong` confirma de una vez que la red, la autenticación y el intérprete de Python (o PowerShell, en Windows) funcionan. El resultado anterior es el formato habitual de salida de Ansible, no una captura de este laboratorio.

> [!TIP]
> La primera vez que Ansible se conecta por SSH a un equipo, SSH pide confirmar la huella del servidor (*host key*). Hay que responder `yes`, o la conexión queda detenida.

---

## Cómo endurecerlo para un entorno real

Esta práctica prioriza que todo funcione en un laboratorio. Para un entorno real, estos cambios son los más importantes.

**1. Proteger la contraseña del inventario con Ansible Vault.** En vez de dejarla en texto plano, se cifra:

```bash
ansible-vault encrypt_string 'MiContraseñaSegura' --name 'ansible_password'
```

El resultado cifrado se pega en el inventario, y al ejecutar los comandos se añade `--ask-vault-pass`.

**2. Usar WinRM sobre HTTPS.** En vez de Basic sobre HTTP (puerto `5985`), se configura un *listener* HTTPS (puerto `5986`) con un certificado, y en el inventario se ajusta `ansible_port=5986` y `ansible_winrm_scheme=https`. Si se usa un certificado autofirmado, ahí sí tiene sentido `ansible_winrm_server_cert_validation=ignore`.

**3. Elegir un transporte que no exponga la contraseña.** Con `ansible_winrm_transport=ntlm` o `kerberos`, la autenticación suele funcionar sin habilitar Basic ni permitir tráfico sin cifrar, y no es necesario modificar `AllowUnencrypted`.

**4. Cerrar la autenticación por contraseña en SSH** una vez que las llaves funcionan: `PasswordAuthentication no` en `/etc/ssh/sshd_config`, como se hizo en la [práctica 07](../07-ssh-password-firewall-hardening).

**5. Limitar `NOPASSWD`.** En vez de `ALL`, se puede restringir `sudo` sin contraseña a los comandos concretos que Ansible necesita.

---

## Demostración en video

Esta práctica cuenta con una demostración en video donde se muestra el proceso completo del laboratorio.

**Video de la práctica:** [Ver demostración en YouTube](https://www.youtube.com/watch?v=sSmjboHNG0A&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE&index=3)

---

## Referencia de comandos

| Comando / archivo | Función |
|---|---|
| `dnf install ansible` | Instala Ansible en el nodo de control |
| `pip3 install pywinrm` | Instala la biblioteca para conectar con Windows por WinRM |
| `ansible --version` | Muestra la versión de Ansible |
| `ssh-copy-id <usuario>@<IP>` | Copia la llave pública SSH al cliente |
| `winrm quickconfig` | Configura WinRM en Windows |
| `/etc/ansible/hosts` | Inventario por defecto de Ansible |
| `ansible <grupo> -m ping` | Comprueba la conexión con un grupo de equipos Linux |
| `ansible <grupo> -m win_ping` | Comprueba la conexión con un grupo de equipos Windows |
| `ansible-vault encrypt_string` | Cifra un valor secreto para usarlo en el inventario |

---

## Solución de problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| `UNREACHABLE` con `Permission denied (publickey)` | La llave pública no está en `authorized_keys` del cliente, o los permisos son incorrectos | Repetir `ssh-copy-id`, o revisar `chmod 700 ~/.ssh` y `chmod 600 authorized_keys` |
| `ssh-copy-id` da *acceso denegado* | El cliente tiene la autenticación por contraseña deshabilitada | Crear `authorized_keys` a mano, como en la Parte B |
| `usermod: group 'wheel' does not exist` | El cliente es Ubuntu | Usar el grupo `sudo` en vez de `wheel` |
| `win_ping` falla con *winrm or requests is not installed* | Falta `pywinrm` en el nodo de control | `sudo pip3 install pywinrm` |
| `win_ping` falla con error de conexión o tiempo de espera | El firewall de Windows bloquea el puerto 5985, o el perfil de red es Público | Pasar la red a Privado y volver a ejecutar `winrm quickconfig` |
| `win_ping` falla con *basic auth disabled* | No se habilitó la autenticación Basic en WinRM | Ejecutar `winrm set winrm/config/service/auth '@{Basic="true"}'` |
| Error de credenciales al conectar con Windows | Usuario o contraseña incorrectos en el inventario | Verificar `ansible_user` y `ansible_password` en `/etc/ansible/hosts` |
| Ansible avisa de que `sudo` pide contraseña | Falta `NOPASSWD` en `sudoers`, o el archivo no se aplicó | Revisar `/etc/sudoers.d/ansible` con `visudo -cf` |
| El módulo `ping` falla por falta de Python en el cliente | El cliente no tiene Python instalado | Instalarlo en el cliente (por ejemplo, `sudo apt install python3`) |

---

[← Volver al laboratorio](../README.md)
