[← Volver al laboratorio](../README.md)

# 27 · Comandos ad-hoc con Ansible

![RHEL](https://img.shields.io/badge/Red%20Hat-RHEL-c084fc?style=flat-square&logo=redhat&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Ad--hoc-f472b6?style=flat-square&logo=ansible&logoColor=white)
![Windows](https://img.shields.io/badge/Linux%20y%20Windows-Clientes-60a5fa?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-34d399?style=flat-square)

Uso de **comandos ad-hoc** de Ansible desde el nodo de control para ejecutar tareas puntuales en los clientes: reiniciar una máquina Linux y copiar un archivo dentro de una máquina Windows, sin escribir ningún *playbook*.

> [!NOTE]
> **Ad-hoc frente a playbook.** Un comando ad-hoc es una **tarea única, de una sola línea**, ideal para acciones rápidas (reiniciar un servidor, copiar un archivo, comprobar un servicio). Un *playbook* es un archivo YAML con varias tareas ordenadas, pensado para procesos **repetibles y versionables**. En ambos casos se usan los mismos **módulos**; lo que cambia es cómo se invocan.

## Objetivo

Aprender la sintaxis de los comandos ad-hoc y comprobar su efecto sobre un cliente Linux y uno Windows, ya configurados en la [práctica 26](../26-ansible-controller-windows-linux).

## Entorno

| Elemento | Valor |
|---|---|
| Nodo de control | Servidor RHEL con Ansible |
| Requisito previo | Inventario con los grupos `linux` y `win` y conectividad probada ([práctica 26](../26-ansible-controller-windows-linux)) |
| Cliente Linux | Grupo `linux` (VM en DigitalOcean) |
| Cliente Windows | Grupo `win` (Windows 10) |

## Índice

- [Sintaxis de un comando ad-hoc](#sintaxis-de-un-comando-ad-hoc)
- [Parte A: Reiniciar el cliente Linux](#parte-a-reiniciar-el-cliente-linux)
- [Parte B: Copiar un archivo en Windows](#parte-b-copiar-un-archivo-en-windows)
- [Demostración en video](#demostración-en-video)
- [Referencia de comandos](#referencia-de-comandos)
- [Solución de problemas frecuentes](#solución-de-problemas-frecuentes)

---

## Sintaxis de un comando ad-hoc

```text
ansible <grupo-o-equipo> -m <módulo> -a "<argumentos>" [-b]
```

| Elemento | Significado |
|---|---|
| `<grupo-o-equipo>` | A quién se aplica: un grupo del inventario (`linux`, `win`) o un equipo concreto |
| `-m <módulo>` | Módulo que se ejecuta (`reboot`, `win_copy`, `ping`...) |
| `-a "<argumentos>"` | Argumentos del módulo, como pares `clave=valor` |
| `-b` | *Become*: ejecuta con privilegios elevados (`sudo` en Linux) |

---

## Parte A: Reiniciar el cliente Linux

**1.** Desde el nodo de control, reiniciamos todas las máquinas del grupo `linux`:

```bash
ansible linux -m reboot -b
```

| Parte | Significado |
|---|---|
| `linux` | Grupo del inventario al que se aplica |
| `-m reboot` | Módulo que reinicia el equipo y **espera a que vuelva a responder** |
| `-b` | Eleva privilegios, porque reiniciar requiere permisos de administrador |

El módulo `reboot` no se limita a enviar la orden de reinicio: espera a que el equipo se apague, vuelva a arrancar y responda por SSH, y solo entonces termina e informa del resultado. Por eso el comando tarda en devolver el control.

> [!NOTE]
> Es una acción **no idempotente**: cada vez que se ejecuta, reinicia el equipo, aunque ya se hubiera reiniciado hace un instante. Conviene ejecutarlo con cuidado sobre grupos con varios servidores, ya que los reinicia todos a la vez (para hacerlo por tandas se usa el parámetro `serial` en un *playbook*).

> [!TIP]
> Con `ansible linux -m ping` se comprueba, justo después, que el equipo volvió a estar disponible.

---

## Parte B: Copiar un archivo en Windows

**1.** Con el archivo `prueba.txt` ya creado en el escritorio del usuario `ansible` de la máquina Windows, lo copiamos a su carpeta de documentos:

```bash
ansible win -m win_copy \
  -a "src='C:/Users/ansible/Desktop/prueba.txt' dest='C:/Users/ansible/Documents/prueba.txt' remote_src=yes"
```

| Parámetro | Significado |
|---|---|
| `win` | Grupo del inventario con los equipos Windows |
| `-m win_copy` | Módulo de copia de archivos para Windows |
| `src` | Archivo de origen |
| `dest` | Ruta de destino |
| `remote_src=yes` | Indica que el origen **ya está en el equipo remoto** |

> [!IMPORTANT]
> **`remote_src=yes` cambia de dónde sale el archivo.** Por defecto, `win_copy` toma `src` del **nodo de control** (el servidor RHEL) y lo envía al cliente. Con `remote_src=yes`, `src` es una ruta **dentro del propio Windows**, y la copia se hace de una carpeta a otra del mismo equipo. En esta práctica se usa la segunda forma, por eso el archivo debe existir de antemano en el escritorio de la máquina Windows.

> [!NOTE]
> Las rutas de Windows se escriben con barras normales (`C:/Users/...`) para evitar problemas con la barra invertida (`\`), que la terminal de Linux interpreta como carácter de escape.

**2.** Ansible responde con el resultado de la tarea. La primera vez, indica `"changed": true` (se creó el archivo). Si se vuelve a ejecutar con el mismo contenido, responde `"changed": false`, porque el archivo de destino ya es idéntico: `win_copy` es **idempotente**.

**3.** (Opcional) Se puede comprobar el resultado desde el nodo de control, con el módulo `win_stat`:

```bash
ansible win -m win_stat -a "path='C:/Users/ansible/Documents/prueba.txt'"
```

Devuelve, entre otros datos, `exists: true` si el archivo llegó a su destino.

> [!NOTE]
> Los ejemplos de salida (`changed: true/false`, `exists: true`) describen el comportamiento estándar de estos módulos; no son una captura de este laboratorio.

---

## Demostración en video

Esta práctica cuenta con una demostración en video donde se muestra el proceso completo del laboratorio.

**Video de la práctica:** [Ver demostración en YouTube](https://www.youtube.com/watch?v=V8wAL_OCT8A&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE&index=2)

---

## Referencia de comandos

| Comando | Función |
|---|---|
| `ansible <grupo> -m <módulo>` | Ejecuta un módulo en un grupo del inventario |
| `ansible <grupo> -m <módulo> -a "<args>"` | Ejecuta un módulo con argumentos |
| `-b` | Ejecuta con privilegios elevados |
| `ansible linux -m reboot -b` | Reinicia los equipos Linux y espera a que vuelvan |
| `ansible win -m win_copy -a "src=... dest=... remote_src=yes"` | Copia un archivo dentro de un equipo Windows |
| `ansible win -m win_stat -a "path=..."` | Consulta si un archivo existe y sus propiedades |
| `ansible win -m win_reboot` | Reinicia los equipos Windows (equivalente de `reboot`) |
| `ansible-doc <módulo>` | Muestra la documentación de un módulo en la terminal |

> [!TIP]
> `ansible-doc win_copy` muestra todos los parámetros de un módulo, con ejemplos, sin salir de la terminal. Es la forma más rápida de consultar la sintaxis de un módulo que no se recuerda.

---

## Solución de problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| `UNREACHABLE` al ejecutar cualquier comando | El cliente no responde o la conexión no está configurada | Repetir las pruebas de la [práctica 26](../26-ansible-controller-windows-linux): `ansible linux -m ping` y `ansible win -m win_ping` |
| `reboot` falla con *Timed out waiting for last boot time check* | El equipo tarda más de lo previsto en volver a arrancar | Aumentar el plazo con `-a "reboot_timeout=900"` |
| `reboot` informa de un error de privilegios | Falta `-b`, o el usuario no tiene `sudo` sin contraseña | Añadir `-b` y revisar `NOPASSWD` en `/etc/sudoers.d/ansible` |
| `win_copy` responde que no encuentra el origen | El archivo no existe en esa ruta del Windows, o con `remote_src=yes` se esperaba que lo tomara del servidor | Verificar la ruta y que el archivo esté en el equipo remoto |
| La carpeta `C:/Users/ansible/...` no existe | El perfil del usuario `ansible` solo se crea al iniciar sesión con él por primera vez | Iniciar sesión una vez con ese usuario en Windows, o usar una ruta que exista |
| La barra invertida (`\`) provoca errores en la ruta | La terminal de Linux interpreta `\` como carácter de escape | Usar barras normales (`C:/Users/...`), o doblar las barras invertidas |
| `module not found` para `win_copy` | Falta la colección de módulos de Windows | Instalar la colección con `ansible-galaxy collection install ansible.windows` |

---

[← Volver al laboratorio](../README.md)
