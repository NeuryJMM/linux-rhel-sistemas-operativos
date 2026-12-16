[← Volver al laboratorio](../README.md)

# 28 · Playbooks de Ansible: Notepad++ en Windows y NGINX en Linux

![RHEL](https://img.shields.io/badge/Red%20Hat-RHEL-c084fc?style=flat-square&logo=redhat&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Playbooks-f472b6?style=flat-square&logo=ansible&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-Linux-60a5fa?style=flat-square&logo=nginx&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Completado-34d399?style=flat-square)

Creación y ejecución de dos **playbooks** de Ansible desde el nodo de control: uno que descarga e instala **Notepad++** en el cliente Windows, y otro que instala y activa **NGINX** en el cliente Linux.

> [!NOTE]
> **Playbook frente a comando ad-hoc.** En la [práctica 27](../27-ansible-adhoc-commands) cada acción era una orden de una línea. Un **playbook** es un archivo **YAML** que agrupa varias tareas ordenadas para un conjunto de equipos. Se puede guardar, versionar, revisar y volver a ejecutar, y describe el **estado deseado** del sistema, no una lista de acciones sueltas.

## Objetivo

Automatizar la instalación de software en dos sistemas operativos distintos con archivos YAML, y comprobar su resultado en cada cliente.

## Entorno

| Elemento | Valor |
|---|---|
| Nodo de control | Servidor RHEL con Ansible |
| Requisito previo | Inventario con los grupos `linux` y `win` y conectividad probada ([práctica 26](../26-ansible-controller-windows-linux)) |
| Cliente Windows | Grupo `win` (Windows 10) |
| Cliente Linux | Grupo `linux` (VM en DigitalOcean) |
| Archivos | `install_notepadpp.yml` e `install_nginx.yml` |

## Índice

- [Anatomía de un playbook](#anatomía-de-un-playbook)
- [Parte A: Playbook para Windows (Notepad++)](#parte-a-playbook-para-windows-notepad)
- [Parte B: Playbook para Linux (NGINX)](#parte-b-playbook-para-linux-nginx)
- [Buenas prácticas y verificación previa](#buenas-prácticas-y-verificación-previa)
- [Demostración en video](#demostración-en-video)
- [Referencia de comandos](#referencia-de-comandos)
- [Solución de problemas frecuentes](#solución-de-problemas-frecuentes)

---

## Anatomía de un playbook

```yaml
- name: Descripción de la jugada (play)
  hosts: grupo        # a qué equipos del inventario se aplica
  become: true        # (opcional) ejecuta con privilegios elevados
  tasks:              # lista de tareas, que se ejecutan en orden
    - name: Descripción de la tarea
      modulo:
        parametro: valor
```

| Elemento | Significado |
|---|---|
| `name` | Texto descriptivo; es lo que se muestra en pantalla al ejecutar |
| `hosts` | Grupo o equipo del inventario al que se aplica |
| `become` | Eleva privilegios (equivale a `-b` en un comando ad-hoc) |
| `tasks` | Lista ordenada de tareas; cada una usa un **módulo** con sus parámetros |

> [!IMPORTANT]
> En YAML **la sangría (indentación) forma parte de la sintaxis**. Se usan espacios, nunca tabuladores, y una sangría incorrecta cambia el significado o produce un error. Se recomienda usar siempre dos espacios por nivel.

---

## Parte A: Playbook para Windows (Notepad++)

**1.** Creamos el archivo del playbook:

```bash
sudo nano install_notepadpp.yml
```

**2.** Contenido:

```yaml
- name: Instalar Notepad++ en Windows
  hosts: win
  tasks:
    - name: Descargar instalador de Notepad++
      win_get_url:
        url: https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.6.8/npp.8.6.8.Installer.x64.exe
        dest: C:\\Users\\ansible\\Downloads\\npp_installer.exe

    - name: Instalar Notepad++
      win_package:
        path: C:\\Users\\ansible\\Downloads\\npp_installer.exe
        state: present
        arguments: /S
```

| Tarea | Módulo | Qué hace |
|---|---|---|
| Descargar el instalador | `win_get_url` | **El propio equipo Windows** descarga el archivo desde la URL (no pasa por el servidor RHEL), por lo que necesita acceso a Internet |
| Instalar Notepad++ | `win_package` | Ejecuta el instalador. `arguments: /S` es la opción de **instalación silenciosa** (sin ventanas ni preguntas) |

**3.** Ejecutamos el playbook:

```bash
ansible-playbook install_notepadpp.yml
```

Ansible muestra cada tarea (`TASK [...]`) con su resultado por equipo (`ok`, `changed`, `failed`) y termina con un resumen (`PLAY RECAP`).

**4.** Verificamos en la máquina Windows: se abre el menú **Inicio**, se busca **Notepad++** y la aplicación debe aparecer instalada.

> [!WARNING]
> **Esta tarea de instalación no es idempotente tal como está escrita.** Para un instalador `.exe`, la documentación de `win_package` indica que se **debe** informar cómo comprobar si el programa ya está instalado: con `product_id` (el nombre de su clave de desinstalación en el registro) o con `creates_path` (un archivo que existe solo si está instalado). Sin eso, el módulo no tiene forma de saberlo y **ejecuta el instalador cada vez que se lanza el playbook**. Una versión idempotente añade, por ejemplo:
>
> ```yaml
>     - name: Instalar Notepad++
>       win_package:
>         path: C:\Users\ansible\Downloads\npp_installer.exe
>         creates_path: C:\Program Files\Notepad++\notepad++.exe
>         state: present
>         arguments: /S
> ```
>
> `C:\Program Files\Notepad++\notepad++.exe` es la ruta de instalación habitual de la versión de 64 bits; conviene comprobarla en el equipo antes de usarla.

> [!NOTE]
> En las rutas, el playbook usa **dos barras invertidas** (`C:\\Users\\...`). Como los valores no están entre comillas, YAML las toma literalmente, y Windows normalmente las acepta porque las barras repetidas se tratan como una sola. Aun así, lo más claro es una sola barra sin comillas (`C:\Users\...`), o barras normales (`C:/Users/...`). Dentro de comillas **dobles**, en cambio, `\\` sí representa una única barra invertida.

> [!TIP]
> El instalador se descarga de Internet y se ejecuta con privilegios de administrador. Una buena práctica es verificar su integridad: tanto `win_get_url` como `win_package` aceptan el parámetro `checksum`, con el que se comprueba que el archivo coincide con la suma publicada por el proyecto antes de usarlo.

---

## Parte B: Playbook para Linux (NGINX)

**1.** Creamos el archivo del playbook:

```bash
sudo nano install_nginx.yml
```

**2.** Contenido:

```yaml
- name: Instalar NGINX en Linux
  hosts: linux
  become: true
  tasks:
    - name: Instalar nginx
      dnf:
        name: nginx
        state: present

    - name: Iniciar y habilitar nginx
      systemd:
        name: nginx
        enabled: true
        state: started
```

| Tarea | Módulo | Qué hace |
|---|---|---|
| Instalar nginx | `dnf` | Instala el paquete `nginx`. `state: present` significa "debe estar instalado": si ya lo está, no hace nada |
| Iniciar y habilitar nginx | `systemd` | `state: started` inicia el servicio y `enabled: true` hace que arranque con el sistema |

`become: true` aplica a **todo** el *play*, porque instalar paquetes y administrar servicios requiere privilegios de administrador.

**3.** Ejecutamos el playbook:

```bash
ansible-playbook install_nginx.yml
```

**4.** Verificamos en el cliente Linux:

```bash
sudo systemctl status nginx
```

El servicio debe aparecer como `active (running)`. También se puede comprobar desde un navegador, visitando la IP de la VM Linux, donde se muestra la página por defecto de NGINX.

> [!IMPORTANT]
> **El módulo `dnf` solo existe en distribuciones de la familia Red Hat** (RHEL, Rocky, AlmaLinux, Fedora). Si el cliente Linux es **Ubuntu o Debian**, como el Droplet de la [práctica 25](../25-terraform-digitalocean-droplet) (`ubuntu-22-04-x64`), la tarea falla porque el equipo no tiene `dnf`. En ese caso se usa el módulo `apt`, o el módulo genérico `package`, que elige el gestor adecuado en cada sistema:
>
> ```yaml
>     - name: Instalar nginx
>       package:
>         name: nginx
>         state: present
> ```

> [!NOTE]
> Para ver la página por defecto desde Internet, el puerto 80 debe estar permitido en el firewall del cliente (`ufw` o `firewalld`) y, en DigitalOcean, en el cortafuegos de la nube si hay uno configurado.

---

## Buenas prácticas y verificación previa

Comandos opcionales, útiles antes de ejecutar un playbook por primera vez:

```bash
ansible-playbook install_nginx.yml --syntax-check   # revisa la sintaxis YAML, sin conectar a nada
ansible-playbook install_nginx.yml --check          # simulación: muestra qué cambiaría, sin cambiar nada
ansible-playbook install_nginx.yml                  # ejecución real
```

**Idempotencia.** Si se ejecuta el mismo playbook **dos veces**, la segunda vez las tareas ya cumplidas aparecen como `ok` en vez de `changed`, y no se repite el trabajo. Es una de las ideas centrales de Ansible, y una forma rápida de comprobar que un playbook está bien escrito (el de NGINX lo cumple; el de Notepad++, solo con la corrección de la Parte A).

> [!TIP]
> Los módulos se pueden escribir con su **nombre completo** (*FQCN*), que evita ambigüedades entre colecciones: `ansible.builtin.dnf`, `ansible.builtin.systemd`, `ansible.windows.win_get_url`, `ansible.windows.win_package`. Es la forma que recomienda la documentación actual de Ansible, aunque los nombres cortos siguen funcionando.

---

## Demostración en video

Esta práctica cuenta con una demostración en video donde se muestra el proceso completo del laboratorio.

**Video de la práctica:** [Ver demostración en YouTube](https://www.youtube.com/watch?v=KhOo9YQ8RZ0&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE)

---

## Referencia de comandos

| Comando / módulo | Función |
|---|---|
| `ansible-playbook <archivo.yml>` | Ejecuta un playbook |
| `ansible-playbook <archivo.yml> --syntax-check` | Valida la sintaxis sin ejecutar nada |
| `ansible-playbook <archivo.yml> --check` | Simula la ejecución sin hacer cambios |
| `win_get_url` | Descarga un archivo desde una URL, directamente en el equipo Windows |
| `win_package` | Instala o desinstala paquetes `.exe`, `.msi` y otros en Windows |
| `dnf` / `apt` / `package` | Instala paquetes en Linux (según la distribución) |
| `systemd` | Inicia, detiene y habilita servicios en Linux |

---

## Solución de problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| `ERROR! We were unable to read ... as YAML` | Error de sangría, o tabuladores en vez de espacios | Revisar la línea indicada; usar solo espacios, dos por nivel |
| `UNREACHABLE` al ejecutar | Falla la conexión con el cliente | Repetir `ansible <grupo> -m ping` / `win_ping` ([práctica 26](../26-ansible-controller-windows-linux)) |
| `win_get_url` falla con error de conexión o TLS | El Windows no tiene Internet, o un proxy/firewall bloquea GitHub | Comprobar la conectividad del cliente y la URL en un navegador |
| `win_get_url` falla con *path not found* | La carpeta de destino no existe (por ejemplo, el perfil `ansible` aún no inició sesión) | Iniciar sesión una vez con ese usuario, o usar una carpeta que exista, como `C:\Windows\Temp` |
| El instalador de Notepad++ se ejecuta en cada ejecución | Falta `product_id` o `creates_path` | Agregar `creates_path`, como se muestra en la Parte A |
| `win_package` falla con código de retorno distinto de 0 | El instalador devolvió un error | Revisar el mensaje (`rc` y `stderr`); comprobar que `/S` sea la opción correcta de ese instalador |
| El módulo `dnf` falla con *No package manager found* o *dnf not found* | El cliente Linux no es de la familia Red Hat | Usar `apt` o `package` |
| `nginx` se instala, pero la página no carga | Servicio detenido, o el puerto 80 bloqueado | `systemctl status nginx` y revisar el firewall del equipo y de la nube |
| `Missing sudo password` | El usuario `ansible` no tiene `sudo` sin contraseña | Revisar `/etc/sudoers.d/ansible` ([práctica 26](../26-ansible-controller-windows-linux)) |

---

[← Volver al laboratorio](../README.md)
