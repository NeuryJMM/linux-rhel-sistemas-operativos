[← Volver al laboratorio](../README.md)

# 25 · Administración web de RHEL con Webmin

![RHEL](https://img.shields.io/badge/Red%20Hat-RHEL-c084fc?style=flat-square&logo=redhat&logoColor=white)
![Webmin](https://img.shields.io/badge/Webmin-Administraci%C3%B3n%20Web-f472b6?style=flat-square)
![Puerto](https://img.shields.io/badge/HTTPS-10000-60a5fa?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-34d399?style=flat-square)

Instalación de **Webmin**, una interfaz web para administrar un servidor Linux, y recorrido por sus módulos principales: usuarios y grupos, servicios del sistema, red, gestor de archivos, paquetes de software y monitoreo de procesos.

> [!NOTE]
> Al igual que otras prácticas de este repositorio, esta no tuvo un How-To escrito por separado: se documentó con capturas de pantalla y notas breves. Algunas capturas incluían, por superposición de la grabación de pantalla, la imagen de la cámara web y una contraseña de prueba escrita a la vista; se taparon antes de publicarlas aquí.

## Objetivo

Administrar un servidor RHEL desde el navegador en lugar de la línea de comandos, y comprobar que las acciones hechas en Webmin (crear un usuario, detener un servicio, cambiar la red) tienen el mismo efecto que sus equivalentes en la terminal.

## Entorno

| Elemento | Valor |
|---|---|
| Distribución | RHEL (Red Hat Enterprise Linux) |
| Software | Webmin, desde su repositorio oficial |
| Acceso web | `https://192.168.0.16:10000` |
| Puerto | `10000/tcp` |
| Servicio | `webmin` |

> [!WARNING]
> **Webmin se ejecuta con privilegios de `root` y expone casi toda la administración del servidor por la red.** Quien consiga entrar a su panel controla el sistema. Por eso conviene protegerlo: contraseña robusta, acceso limitado por firewall a las IP de administración (no abrir el `10000` a Internet), certificado HTTPS válido en producción y, si es posible, autenticación en dos factores (Webmin incluye soporte propio, y la [práctica 18](../18-ssh-2fa-google-authenticator) explica el concepto aplicado a SSH).

## Índice

- [Parte A: Instalar Webmin](#parte-a-instalar-webmin)
- [Parte B: Acceder al panel](#parte-b-acceder-al-panel)
- [Parte C: Usuarios y grupos](#parte-c-usuarios-y-grupos)
- [Parte D: Servicios del sistema](#parte-d-servicios-del-sistema)
- [Parte E: Configuración de red](#parte-e-configuración-de-red)
- [Parte F: Gestor de archivos](#parte-f-gestor-de-archivos)
- [Parte G: Paquetes de software](#parte-g-paquetes-de-software)
- [Parte H: Monitoreo de procesos](#parte-h-monitoreo-de-procesos)
- [Demostración en video](#demostración-en-video)
- [Referencia de comandos](#referencia-de-comandos)
- [Solución de problemas frecuentes](#solución-de-problemas-frecuentes)

---

## Parte A: Instalar Webmin

**1.** Creamos el archivo del repositorio oficial de Webmin e instalamos el paquete:

```bash
sudo tee /etc/yum.repos.d/webmin.repo<<EOF
[Webmin]
name=Webmin Distribution Neutral
baseurl=https://download.webmin.com/download/yum
enabled=1
gpgcheck=1
gpgkey=https://download.webmin.com/jcameron-key.asc
EOF

sudo dnf install webmin -y
```

![Creación del repositorio de Webmin e instalación con dnf](images/a01-repo-webmin-dnf-install.jpg)


> [!NOTE]
> `gpgcheck=1` obliga a `dnf` a verificar la firma de cada paquete con la clave pública del autor (`gpgkey`), lo que garantiza que el paquete proviene del repositorio oficial y no fue alterado. En la captura aparece además el mensaje *"Waiting for process with pid ... to finish"*: `dnf` espera a que termine otro proceso de `dnf` que tenía bloqueada la base de datos de paquetes; es normal y se resuelve solo.

**2.** Habilitamos e iniciamos el servicio:

```bash
sudo systemctl enable --now webmin
```

![systemctl enable --now webmin](images/a02-systemctl-enable-webmin.jpg)


**3.** Abrimos el puerto de Webmin en el firewall y recargamos la configuración:

```bash
sudo firewall-cmd --permanent --add-port=10000/tcp
sudo firewall-cmd --reload
```

![Apertura del puerto 10000/tcp en el firewall](images/a03-firewall-puerto-10000.jpg)


> [!NOTE]
> La advertencia `ALREADY_ENABLED: 10000:tcp` de la captura indica que el puerto ya estaba permitido; no es un error y no cambia nada.

---

## Parte B: Acceder al panel

**1.** Desde el navegador, entramos a la dirección del servidor por el puerto 10000:

```text
https://192.168.0.16:10000
```

Webmin usa un certificado **autofirmado**, así que el navegador muestra una advertencia de conexión no segura. Es lo esperado en un laboratorio; se acepta el riesgo para continuar.

**2.** Iniciamos sesión como superusuario (`root` y su contraseña).

![Pantalla de inicio de sesión de Webmin](images/b01-login-webmin.jpg)


**3.** Tras entrar, se muestra el **Dashboard**, con el uso de CPU, memoria y disco, y la información general del sistema.

![Panel principal (Dashboard) de Webmin](images/b02-dashboard.png)


**4.** El menú lateral agrupa los módulos por categorías. En **System** están, entre otros, *Bootup and Shutdown*, *Running Processes*, *Software Packages*, *Scheduled Cron Jobs* y *Users and Groups*.

![Menú System de Webmin](images/b03-menu-system.jpg)


---

## Parte C: Usuarios y grupos

**1.** En **System → Users and Groups** se listan los usuarios locales del sistema. Se desplaza hacia abajo para ver la lista completa.

![Users and Groups: lista de usuarios locales](images/c01-lista-usuarios.jpg)


**2.** Para crear un usuario, se usa el botón **Create a new user**.

![Botón Create a new user](images/c02-crear-usuario-boton.jpg)


**3.** En el formulario se define el identificador (`User ID`, automático o manual), el nombre real, el directorio personal y la contraseña (**Normal password**).

![Formulario de creación de usuario (contraseña oculta)](images/c03-formulario-usuario.png)


**4.** Al final del formulario, la sección **Upon Creation** permite decidir si se crea el directorio personal y si se copian los archivos de plantilla. En esta práctica ambas opciones se dejaron en **No**. Se confirma con **Create**.

![Opciones al crear: directorio personal y archivos de plantilla](images/c04-opciones-creacion.jpg)


> [!NOTE]
> Equivale a ejecutar `useradd` con su contraseña, como en la [práctica 01](../01-user-group-management). Con *Create home directory* en **No**, el usuario se crea sin carpeta personal, lo que se parece a `useradd -M`.

**5.** El nuevo usuario aparece al final de la lista.

![El nuevo usuario aparece en la lista](images/c05-usuario-en-lista.jpg)


**6.** Al hacer clic sobre un usuario se abre su pantalla de edición, con los datos de la cuenta, los grupos a los que pertenece y las acciones que se aplican al guardar. Desde esa misma pantalla existen otras opciones, como **clonar** el usuario o **eliminarlo**: para eliminarlo, se desplaza hasta el final y se pulsa **Delete**.

![Pantalla de edición de un usuario](images/c06-editar-usuario.png)


**7.** Webmin pide confirmación antes de eliminar. En la captura se elimina el usuario `montero`, con la casilla *Delete user in other modules?* marcada, para que el usuario también se quite de otros módulos de Webmin donde aparezca.

![Confirmación para eliminar un usuario](images/c07-eliminar-usuario.jpg)


> [!WARNING]
> Eliminar un usuario desde Webmin es una acción real sobre el sistema, igual que `userdel`. Si se marca la opción de borrar también su directorio personal, esos archivos se pierden.

**8.** La **estrella** junto al título de cada módulo permite agregarlo a **favoritos**, para tenerlo a mano en el menú.

![Estrella para agregar un módulo a favoritos](images/c08-favoritos-estrella.jpg)


---

## Parte D: Servicios del sistema

Para esta parte se usa el sitio WordPress de la [práctica 24](../24-docker-compose-wordpress), que funciona sobre Docker, de modo que el efecto de detener el servicio se ve de inmediato en el navegador.

**1.** Antes de empezar, el sitio responde con normalidad.

![Sitio WordPress de la práctica 24 funcionando](images/d01-wordpress-activo.jpg)


**2.** En **System → Bootup and Shutdown** aparecen todos los servicios de `systemd`, con su estado y si arrancan al iniciar el sistema.

![Bootup and Shutdown: lista de servicios](images/d02-bootup-shutdown.jpg)


**3.** Entre ellos están `docker` (*Docker Application Container Engine*) y `docker.socket`, ambos activos.

![Servicios docker y docker.socket activos](images/d03-docker-servicios.jpg)


**4.** Al hacer clic en un servicio se abre el detalle de su unidad `systemd`, con los botones para iniciarlo, detenerlo, reiniciarlo y modificar si arranca al iniciar el sistema.

![Detalle de la unidad docker.service](images/d04-docker-service-detalle.png)


**5.** Detenemos el servicio. Webmin lo ejecuta y muestra el resultado:

![Deteniendo docker.service](images/d05-deteniendo-docker.jpg)


> [!NOTE]
> El aviso *"Stopping docker.service, but it can still be activated by: docker.socket"* significa que, aunque el servicio se detuvo, el socket `docker.socket` sigue activo y volvería a iniciar `docker.service` en cuanto algo intente comunicarse con Docker (por ejemplo, un comando `docker`). Si se quiere que Docker permanezca detenido, hay que detener también la unidad `docker.socket`.

**6.** Al recargar la página de WordPress, el sitio ya no responde: al detenerse el motor de Docker, los contenedores que ejecuta dejan de funcionar.

![El sitio deja de responder tras detener Docker](images/d06-wordpress-inaccesible.jpg)


**7.** Volvemos a iniciar el servicio desde su pantalla de detalle.

![docker.service: volver a iniciarlo](images/d07-docker-iniciar.png)


**8.** Al recargar de nuevo, el sitio vuelve a responder. Equivale a `systemctl stop docker` y `systemctl start docker`, con la diferencia de que aquí se hace desde el navegador.

![El sitio vuelve a responder](images/d08-wordpress-recuperado.png)


---

## Parte E: Configuración de red

**1.** En **Networking → Network Configuration → Network Interfaces** se listan las interfaces del servidor.

![Network Configuration: lista de interfaces](images/e01-network-interfaces.jpg)


**2.** Al editar una interfaz (`ens160`), se ven sus parámetros de arranque: si se activa al iniciar, la configuración IPv4 (sin dirección, desde DHCP, desde BOOTP o **estática**) y la IPv6. Aquí está en configuración **estática**, con la dirección `192.168.0.16` y la máscara `255.255.255.0`.

![Parámetros de la interfaz ens160: IPv4 estática](images/e02-ens160-ipv4.jpg)


> [!CAUTION]
> Los botones **Save and Apply** aplican el cambio de red de inmediato. Si se modifica la dirección de la interfaz **por la que se está conectado a Webmin**, la sesión se corta y, si la nueva dirección es incorrecta, se pierde el acceso al servidor. Conviene usar **Save** (guarda sin aplicar) y comprobar la configuración antes de aplicarla, o tener a mano la consola de la máquina virtual.

> [!TIP]
> En RHEL 8 la red suele gestionarse con **NetworkManager** (como en la [práctica 03](../03-linux-networking)). Tras un cambio hecho desde Webmin, conviene verificar con `nmcli` o `ip a` que el cambio quedó reflejado donde se esperaba.

---

## Parte F: Gestor de archivos

**1.** En **Tools → File Manager** se navega por el sistema de archivos del servidor: árbol de directorios a la izquierda, contenido de la carpeta a la derecha, con el tamaño, el propietario, los permisos y la fecha de modificación de cada archivo. En la captura, la carpeta `materia2` contiene `estudiante.txt` y `prueba.txt`.

![File Manager: carpeta materia2](images/f01-file-manager.jpg)


**2.** Se puede abrir un archivo para verlo o editarlo directamente en el navegador. Aquí, `estudiante.txt` (`/home/nmontero/Desktop/materia2`).

![Visualización de estudiante.txt](images/f02-ver-archivo.png)


**3.** Con clic derecho sobre un archivo se despliega el menú contextual: copiar, cortar, pegar, eliminar, ver, editar, renombrar, descargar y consultar sus propiedades, entre otras opciones.

![Menú contextual de un archivo](images/f03-menu-contextual.jpg)


**4.** Para eliminar un archivo, Webmin pide confirmación y avisa de que la eliminación es **permanente**. Aquí se elimina `prueba.txt`.

![Confirmación de eliminación permanente](images/f04-eliminar-archivo.jpg)


> [!WARNING]
> *Permanently delete* significa que el archivo no pasa por ninguna papelera: se borra directamente, como con `rm`.

---

## Parte G: Paquetes de software

**1.** En **System → Software Packages**, la pestaña **Install a new package** permite instalar un paquete desde los repositorios de YUM/DNF. Se escribe el nombre (`htop`) y se pulsa **Install**.

![Software Packages: instalar htop desde YUM](images/g01-instalar-paquete-yum.jpg)


**2.** Webmin ejecuta `dnf` y muestra el resultado:

![Resultado de la instalación](images/g02-resultado-instalacion.jpg)


En esta ejecución, `dnf` responde **"Nothing to do"** y Webmin informa de que **no se instaló ningún paquete**.

> [!NOTE]
> *"Nothing to do"* indica que `dnf` no tenía nada que instalar ni actualizar para `htop`, lo que normalmente significa que el paquete **ya estaba instalado y en su última versión**. Para confirmarlo se puede ejecutar `rpm -q htop` en la terminal. Si el paquete no existía, el resultado habría sido una instalación normal, con su lista de dependencias.

**3.** En **System → Software Package Updates** se listan las actualizaciones disponibles para el sistema, que pueden seleccionarse y aplicarse desde la misma pantalla.

![Software Package Updates](images/g03-actualizaciones.png)


---

## Parte H: Monitoreo de procesos

**1.** En el **Dashboard** se consulta el historial de uso de recursos del servidor a lo largo del tiempo.

![Dashboard: historial de recursos](images/h01-dashboard-graficos.png)


**2.** **System → Running Processes** lista los procesos en ejecución. Tiene varias pestañas: **PID** (árbol de procesos), **User** (agrupados por usuario), **Memory** (ordenados por uso de memoria), **CPU** (ordenados por uso de procesador), **Search** (búsqueda) y **Run** (ejecutar un comando).

![Running Processes: lista de procesos](images/h02-procesos-cpu.png)


**3.** La pestaña de **memoria** ordena los procesos por la memoria que consumen, útil para encontrar cuál agota los recursos.

![Running Processes: pestaña de memoria](images/h03-procesos-memoria.jpg)


**4.** La vista de **árbol** (PID) muestra la relación entre procesos padre e hijo.

![Running Processes: vista de árbol (PID)](images/h04-procesos-arbol.jpg)


> [!TIP]
> Es el equivalente gráfico de `top`, `htop` o `ps aux`. Desde esta pantalla también se pueden enviar señales a un proceso (por ejemplo, terminarlo), con los mismos efectos que `kill`.

---

## Demostración en video

Esta práctica cuenta con una demostración en video donde se muestra el recorrido completo del laboratorio.

**Video de la práctica:** [Ver demostración en YouTube](https://www.youtube.com/watch?v=MzA-sE3CvR0)

---

## Referencia de comandos

| Comando / elemento | Función |
|---|---|
| `/etc/yum.repos.d/webmin.repo` | Define el repositorio oficial de Webmin |
| `dnf install webmin -y` | Instala Webmin |
| `systemctl enable --now webmin` | Habilita e inicia el servicio de Webmin |
| `firewall-cmd --permanent --add-port=10000/tcp` | Permite el acceso al panel de Webmin |
| `https://<servidor>:10000` | Dirección del panel de Webmin |
| System → Users and Groups | Equivale a `useradd`, `usermod` y `userdel` |
| System → Bootup and Shutdown | Equivale a `systemctl start/stop/enable/disable` |
| Networking → Network Interfaces | Equivale a editar la configuración de red (`nmcli`) |
| Tools → File Manager | Gestión de archivos desde el navegador |
| System → Software Packages | Equivale a `dnf install` y `dnf remove` |
| System → Running Processes | Equivale a `ps`, `top` y `kill` |

---

## Solución de problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| No carga `https://<IP>:10000` | El servicio no está activo, o el firewall bloquea el puerto | Verificar `systemctl status webmin` y `firewall-cmd --list-ports` |
| El navegador no deja entrar por la advertencia del certificado | Webmin usa un certificado autofirmado | Aceptar el riesgo en un laboratorio, o instalar un certificado válido en producción |
| Se entra por `http://` y la página no responde | Webmin escucha por HTTPS en el puerto 10000 | Usar `https://` |
| `dnf` queda *"Waiting for process with pid..."* | Otro proceso de `dnf` tiene bloqueada la base de datos | Esperar a que termine, o comprobar con `ps aux \| grep dnf` |
| Webmin dice *"No packages were installed"* | El paquete ya estaba instalado, o no existe en los repositorios activos | Verificar con `rpm -q <paquete>` y `dnf search <paquete>` |
| El servicio detenido vuelve a iniciarse solo | Una unidad de socket (por ejemplo `docker.socket`) lo reactiva | Detener también la unidad de socket correspondiente |
| Se perdió el acceso a Webmin tras cambiar la IP | Se aplicó una dirección de red incorrecta con *Save and Apply* | Entrar por la consola de la VM y corregir la configuración de red |
| Se eliminó un usuario o archivo por error | Webmin ejecuta la acción de inmediato, sin papelera | Restaurar desde una copia de seguridad |

---

[← Volver al laboratorio](../README.md)
