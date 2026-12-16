[← Volver al laboratorio](../README.md)

# 30 · Central telefónica IP con Issabel PBX y Linphone

![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-8-c084fc?style=flat-square&logo=rockylinux&logoColor=white)
![Issabel](https://img.shields.io/badge/Issabel-PBX-f472b6?style=flat-square)
![Asterisk](https://img.shields.io/badge/Asterisk-VoIP-60a5fa?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-34d399?style=flat-square)

Despliegue de una **central telefónica IP (PBX)** con **Issabel** sobre una máquina virtual en la nube (DigitalOcean, con Rocky Linux 8), creación de dos extensiones SIP y conexión de un teléfono por software (**Linphone**) para realizar una llamada entre ellas.

> [!NOTE]
> **Qué es cada pieza.** **Asterisk** es el motor de telefonía de código abierto. **Issabel** es una plataforma que incluye Asterisk, una base de datos (MariaDB) y un **portal web** para administrarlo todo sin editar archivos. **SIP** es el protocolo de señalización (registrar teléfonos, iniciar y terminar llamadas) y **RTP** es el que transporta el **audio** de la llamada. Una **extensión** es el número interno de cada teléfono.

> [!WARNING]
> **Una central telefónica expuesta a Internet es un objetivo constante.** Los puertos SIP públicos reciben escaneos y ataques de fuerza bruta a diario. Si un atacante adivina la clave de una extensión, puede **hacer llamadas de pago a cuenta del dueño de la central** (fraude telefónico). Por eso esta práctica debe hacerse como laboratorio, con claves fuertes y únicas, con las reglas de firewall más restrictivas que sea posible, y **destruyendo el Droplet al terminar**.

## Objetivo

Instalar y configurar una PBX, registrar dos extensiones SIP y verificar la comunicación de voz entre ellas con un teléfono por software.

## Entorno

| Elemento | Valor |
|---|---|
| Nube | DigitalOcean (Droplet) |
| Sistema operativo | Rocky Linux 8 |
| Recursos | Al menos 1 GB de RAM (recomendado por la guía) |
| PBX | Issabel 5, con Asterisk 16 o 18 |
| Base de datos | MariaDB |
| Teléfono por software | Linphone (Windows, macOS, Android o iOS) |
| Extensiones | `2221` (estudiante) y `2220` (profesor) |
| Protocolos y puertos | SIP `5060/udp`, RTP `10000-20000/udp`, web `80/tcp`, SSH `22/tcp` |

## Índice

- [Parte A: Crear la máquina virtual](#parte-a-crear-la-máquina-virtual)
- [Parte B: Instalar Issabel](#parte-b-instalar-issabel)
- [Parte C: Fail2Ban](#parte-c-fail2ban)
- [Parte D: Firewall en DigitalOcean](#parte-d-firewall-en-digitalocean)
- [Parte E: Portal web y extensiones](#parte-e-portal-web-y-extensiones)
- [Parte F: Verificar el funcionamiento](#parte-f-verificar-el-funcionamiento)
- [Parte G: Configurar Linphone](#parte-g-configurar-linphone)
- [Al terminar: eliminar los recursos](#al-terminar-eliminar-los-recursos)
- [Referencia de comandos](#referencia-de-comandos)
- [Solución de problemas frecuentes](#solución-de-problemas-frecuentes)

---

## Parte A: Crear la máquina virtual

En el panel de DigitalOcean, se crea un nuevo **Droplet** con estas opciones:

| Opción | Valor |
|---|---|
| Distribución | **Rocky Linux 8** |
| Plan | El que se ajuste a las necesidades, con **al menos 1 GB de RAM** |
| Región | La que se prefiera |
| Autenticación | **Clave SSH** (recomendada) o contraseña de `root` |

Una vez creado, se anota la **dirección IP pública** del Droplet.

> [!TIP]
> La autenticación por **clave SSH** es preferible a la contraseña de `root`: un servidor público recibe intentos de acceso por SSH constantemente. La [práctica 26](../26-terraform-digitalocean-droplet) muestra cómo crear Droplets con **Terraform**, en vez de hacerlo a mano desde el panel.

---

## Parte B: Instalar Issabel

**1.** Nos conectamos al Droplet por SSH con su IP pública:

```bash
ssh root@<IP_DE_TU_VM>
```

**2.** Actualizamos el sistema e instalamos `wget`:

```bash
yum update -y
yum install wget -y
```

**3.** Descargamos, damos permisos y ejecutamos el script de instalación de Issabel:

```bash
wget http://repo.issabel.org/issabel5-netinstall.sh
chmod +x issabel5-netinstall.sh
./issabel5-netinstall.sh
```

> [!WARNING]
> Esta descarga usa **HTTP**, sin cifrado, y el script se ejecuta después como `root`. Un atacante situado en la ruta de red podría alterar el archivo durante la descarga y ejecutar código arbitrario con máximos privilegios en el servidor. Conviene usar **HTTPS** si el sitio oficial lo ofrece, revisar el contenido del script antes de ejecutarlo (`less issabel5-netinstall.sh`) y comprobar la dirección en la documentación oficial de Issabel.

**4.** El instalador es interactivo y pide:

| Pregunta | Qué responder |
|---|---|
| Versión de Asterisk | `16` o `18` |
| Contraseña de MariaDB (MySQL) | Una contraseña **robusta**, que se introduce y se confirma |
| Contraseña del portal web (admin) | Una contraseña **segura y distinta** de la predeterminada |

> [!NOTE]
> Las versiones 16 y 18 de Asterisk son de generaciones anteriores y pueden haber llegado al **fin de su soporte de seguridad**. Conviene consultar en la web oficial de Asterisk qué versiones siguen recibiendo actualizaciones antes de usarlas fuera de un laboratorio.

La instalación **tarda un buen rato**. Al terminar, la máquina virtual **se reinicia sola**, por lo que hay que volver a conectarse por SSH.

---

## Parte C: Fail2Ban

La guía original indica **deshabilitar Fail2Ban**:

```bash
sudo systemctl stop fail2ban
sudo systemctl disable fail2ban
```

> [!CAUTION]
> **Fail2Ban bloquea automáticamente las direcciones IP que fallan repetidamente al autenticarse**, y es una de las pocas defensas automáticas contra la fuerza bruta de SIP y SSH. Desactivarlo en un servidor con los puertos expuestos a Internet, y con claves de extensión simples, es precisamente lo que buscan los atacantes de fraude telefónico. Es habitual desactivarlo en laboratorios porque bloquea al propio usuario tras unos intentos fallidos con Linphone, pero hay una alternativa que mantiene la protección.

**Alternativa recomendada:** dejar Fail2Ban **activo** y añadir la IP desde la que se trabaja a la lista de excepciones, para que no se bloquee a sí misma:

```bash
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 <TU_IP_PUBLICA>
```

```bash
sudo systemctl restart fail2ban
```

Si ya se bloqueó una IP, se consulta y se libera con:

```bash
sudo fail2ban-client status
sudo fail2ban-client set <nombre-de-la-jaula> unbanip <IP>
```

---

## Parte D: Firewall en DigitalOcean

Se configura el firewall del Droplet para permitir solo el tráfico necesario:

| Servicio | Protocolo | Puerto(s) | Función |
|---|---|---|---|
| Acceso web | TCP | `80` | Acceso al portal web de Issabel |
| SSH | TCP | `22` | Acceso remoto al servidor |
| SIP | UDP | `5060` | Señalización de las llamadas |
| RTP | UDP | `10000-20000` | Flujo del audio de las llamadas |

> [!IMPORTANT]
> **Limitar el origen de cada regla.** Por defecto, un firewall permite el tráfico desde **cualquier dirección**. Lo prudente es restringir los puertos de administración (`22` y `80`) a **tu propia IP**, y los de telefonía (`5060` y `10000-20000`) a las IP de los teléfonos que se van a usar. Si el laboratorio lo permite, es la medida con más efecto contra el fraude telefónico.

> [!NOTE]
> El portal web funciona por **HTTP (puerto 80), sin cifrado**: la contraseña de administrador viaja en claro. Es aceptable en un laboratorio con acceso limitado por IP; en un uso real, el portal debería servirse por **HTTPS** (puerto `443`). Si el sistema tiene además un firewall local activo, también debe permitir estos puertos.

---

## Parte E: Portal web y extensiones

**1.** Accedemos al portal desde el navegador:

```text
http://<IP_DE_TU_VM>
```

Usuario: `admin`. Contraseña: la definida durante la instalación.

**2.** Creamos las extensiones: **PBX → PBX Configuration → Extensions**. Se selecciona **Generic SIP Device** y se pulsa **Submit**.

**Extensión 2221 (estudiante):**

| Campo | Valor |
|---|---|
| User Extension | `2221` |
| Display Name | `Estudiante_<TuNombre>` |
| Secret | `<SECRET_FUERTE_1>` |

**Extensión 2220 (profesor):**

| Campo | Valor |
|---|---|
| User Extension | `2220` |
| Display Name | `Profesor_2220` |
| Secret | `<SECRET_FUERTE_2>` |

**3.** Se pulsa **Apply Configuration Changes** para que los cambios se apliquen en Asterisk.

> [!IMPORTANT]
> Los *secrets* se sustituyeron por marcadores. La guía original usaba **la misma clave sencilla para las dos extensiones**; en un servidor público conviene usar un *secret* **largo, aleatorio y distinto para cada extensión** (por ejemplo, 16 caracteres o más, generados con un gestor de contraseñas). Ese *secret* es lo único que impide que alguien se registre como esa extensión y llame a nombre de la central.

> [!NOTE]
> En Issabel, los cambios hechos en el portal **no se aplican** hasta pulsar **Apply Configuration Changes** (el aviso aparece como una barra en la parte superior de la pantalla). Olvidarlo es el motivo más común de que una extensión recién creada no se pueda registrar.

---

## Parte F: Verificar el funcionamiento

Esta sección **no formaba parte de la guía original** (que estaba incompleta). Son comprobaciones generales en el servidor.

**1.** Ver los teléfonos registrados (para extensiones de tipo *Generic SIP Device*, que usan el módulo `chan_sip`):

```bash
asterisk -rx "sip show peers"
```

Si el sistema usa **PJSIP** en vez de `chan_sip`, el comando equivalente es:

```bash
asterisk -rx "pjsip show endpoints"
```

**2.** Observar la actividad de una llamada en directo, con detalle, desde la consola de Asterisk:

```bash
asterisk -rvvv
```

**3.** Comprobar el estado de las IP bloqueadas por Fail2Ban, si está activo:

```bash
sudo fail2ban-client status
```

---

## Parte G: Configurar Linphone

**1.** Se descarga Linphone desde su sitio oficial (`https://www.linphone.org`) y se instala en el dispositivo (Windows, macOS, Android o iOS).

**2.** Se abre Linphone y se agrega una cuenta SIP, en **Configuración → Cuentas SIP** (los nombres exactos de los menús cambian según la versión):

| Campo | Valor |
|---|---|
| Nombre de usuario | `2221` |
| Contraseña | El `<SECRET_FUERTE_1>` de la extensión |
| Servidor o dominio | `<IP_DE_TU_VM>` |
| Transporte | `UDP` |

**3.** Para verificar la comunicación, desde la extensión `2221` se llama a la `2220`. Para que la llamada tenga destino, hace falta **un segundo teléfono registrado como `2220`** (por ejemplo, Linphone en otro dispositivo, o la cuenta de otra persona).

**4.** Si algo falla, se confirma que el firewall permita el tráfico **SIP y RTP** (Parte D).

---

## Al terminar: eliminar los recursos

> [!WARNING]
> Un Droplet **genera cobros mientras exista**, y una central expuesta a Internet sigue recibiendo ataques aunque no se use. Al terminar el laboratorio, se **destruye el Droplet** desde el panel (o con `terraform destroy`, si se creó con Terraform), y se cambian o se descartan las contraseñas de MariaDB, del portal y de las extensiones.

---

## Referencia de comandos

| Comando | Función |
|---|---|
| `yum update -y` | Actualiza el sistema |
| `./issabel5-netinstall.sh` | Ejecuta el instalador interactivo de Issabel |
| `systemctl stop/disable fail2ban` | Detiene / deshabilita Fail2Ban (no recomendado en un servidor público) |
| `fail2ban-client status` | Muestra las jaulas activas y las IP bloqueadas |
| `fail2ban-client set <jaula> unbanip <IP>` | Libera una IP bloqueada |
| `asterisk -rx "sip show peers"` | Lista los teléfonos SIP registrados (`chan_sip`) |
| `asterisk -rx "pjsip show endpoints"` | Lo mismo, si se usa PJSIP |
| `asterisk -rvvv` | Abre la consola de Asterisk con registro detallado |

---

## Solución de problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| El portal web no carga | El puerto `80` está bloqueado en el firewall, o el servidor sigue instalando/reiniciando | Revisar el firewall de DigitalOcean y esperar a que termine el reinicio |
| Linphone no registra la cuenta | Usuario, *secret* o IP incorrectos, o el puerto `5060/udp` bloqueado | Comprobar los datos y el firewall; revisar `asterisk -rx "sip show peers"` |
| La extensión recién creada no existe para Asterisk | No se pulsó **Apply Configuration Changes** | Pulsarlo y esperar a que termine |
| La llamada conecta pero **no se oye nada** o el audio es de un solo sentido | Los puertos RTP `10000-20000/udp` están bloqueados, o hay NAT sin configurar | Abrir los puertos RTP; revisar la configuración de NAT de la extensión |
| Una IP legítima quedó bloqueada | Fail2Ban la bloqueó tras intentos fallidos | `fail2ban-client set <jaula> unbanip <IP>`, y añadirla a `ignoreip` |
| Aparecen llamadas o registros desconocidos | Escaneo o ataque contra los puertos SIP | Restringir los orígenes en el firewall, cambiar los *secrets* y dejar Fail2Ban activo |
| El script de instalación no avanza | Poca memoria en el Droplet | Usar un plan con más RAM |
| `Permission denied (publickey)` al hacer SSH | La clave no coincide con la configurada en el Droplet | Verificar la llave con `ssh -i <ruta-de-la-llave> root@<IP>` |

---

<!-- Demostración en video: agregar aquí el enlace de YouTube cuando esté disponible -->

[← Volver al laboratorio](../README.md)
