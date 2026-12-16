[← Volver al laboratorio](../README.md)

# 25 · Infraestructura como código: una VM en DigitalOcean con Terraform

![RHEL](https://img.shields.io/badge/Red%20Hat-RHEL-c084fc?style=flat-square&logo=redhat&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-f472b6?style=flat-square&logo=terraform&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-Droplet-60a5fa?style=flat-square&logo=digitalocean&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Completado-34d399?style=flat-square)

Despliegue de una máquina virtual (*Droplet*) en la nube de **DigitalOcean** usando **Terraform**, una herramienta de **infraestructura como código (IaC)**: la infraestructura se describe en archivos de texto y Terraform se encarga de crearla, de forma repetible y versionable.

## Objetivo

Definir una VM en la nube mediante código, desplegarla con unos pocos comandos desde un servidor RHEL y conectarse a ella por SSH, sin crearla manualmente desde el panel web.

## Entorno

| Elemento | Valor |
|---|---|
| Equipo de control | Servidor RHEL (Red Hat Enterprise Linux), donde se ejecuta Terraform |
| Herramienta | Terraform, instalado desde el repositorio oficial de HashiCorp |
| Proveedor de nube | DigitalOcean (`digitalocean/digitalocean`, versión `~> 2.0`) |
| Recurso creado | Droplet `OS3vm` |
| Imagen | `ubuntu-22-04-x64` |
| Región | `nyc1` (Nueva York) |
| Tamaño | `s-1vcpu-1gb` (1 vCPU, 1 GB de RAM) |
| Acceso | SSH con llave pública |

> [!NOTE]
> **Cómo funciona Terraform.** Se escribe en archivos `.tf` el estado **deseado** de la infraestructura (por ejemplo, "una VM con estas características"). Terraform compara ese estado con lo que ya existe en la nube y calcula qué crear, modificar o eliminar para alcanzarlo. El **proveedor** (*provider*) es el componente que sabe comunicarse con la API de cada plataforma; aquí, el de DigitalOcean.

> [!WARNING]
> **Esta práctica crea recursos que se cobran.** Un Droplet genera costo por el tiempo que permanece activo, aunque no se use. Al terminar el laboratorio conviene destruirlo (ver [Parte H](#parte-h-eliminar-los-recursos)) para no seguir pagando.

> [!CAUTION]
> **Dos archivos de este proyecto contienen secretos y nunca deben subirse a un repositorio:** `terraform.tfvars` (guarda el token de la API) y `terraform.tfstate` (el estado de Terraform, que puede contener datos sensibles de la infraestructura). Más abajo se incluye un `.gitignore` para evitarlo. Un token de DigitalOcean con permisos de lectura y escritura permite **crear y borrar recursos y generar gastos** a nombre de la cuenta.

## Índice

- [Parte A: Crear el token de API](#parte-a-crear-el-token-de-api-en-digitalocean)
- [Parte B: Registrar la llave SSH](#parte-b-registrar-la-llave-ssh)
- [Parte C: Instalar Terraform](#parte-c-instalar-terraform-en-rhel)
- [Parte D: Crear el proyecto](#parte-d-crear-el-proyecto-de-terraform)
- [Parte E: Definir el Droplet](#parte-e-definir-el-droplet)
- [Parte F: Validar y desplegar](#parte-f-validar-y-desplegar)
- [Parte G: Verificar y conectarse](#parte-g-verificar-y-conectarse)
- [Parte H: Eliminar los recursos](#parte-h-eliminar-los-recursos)
- [Demostración en video](#demostración-en-video)
- [Referencia de comandos](#referencia-de-comandos)
- [Solución de problemas frecuentes](#solución-de-problemas-frecuentes)

---

## Parte A: Crear el token de API en DigitalOcean

El token es la credencial con la que Terraform se autentica ante la API de DigitalOcean.

**1.** En el panel de DigitalOcean: **API** → **Generate New Token**.

**2.** Asignamos un nombre (`terraform-token`), seleccionamos el permiso **Read and Write** (acceso completo) y pulsamos **Generate Token**.

> [!IMPORTANT]
> DigitalOcean muestra el token **una sola vez**, al generarlo. Hay que copiarlo en ese momento y guardarlo en un lugar seguro; si se pierde, se genera uno nuevo. Si la interfaz ofrece permisos personalizados (*custom scopes*), es preferible limitarlos a lo que Terraform necesita (en esta práctica, crear Droplets y leer las llaves SSH), en vez de dar acceso total a la cuenta.

---

## Parte B: Registrar la llave SSH

Con la llave pública registrada en DigitalOcean, el Droplet se crea ya autorizado para que nos conectemos a él sin contraseña.

**1.** En el servidor RHEL, mostramos la llave pública:

```bash
sudo nano ~/.ssh/id_rsa.pub
```

> [!TIP]
> Para solo **ver** un archivo, `cat ~/.ssh/id_rsa.pub` es más seguro que abrirlo con un editor, porque evita modificarlo por accidente. Además, no hace falta `sudo`: es un archivo del propio usuario.

**2.** Copiamos el contenido. Si el archivo no existe, se crea el par de llaves con `ssh-keygen`.

**3.** En DigitalOcean: **Settings** → **Security** → **Add SSH Key**, y pegamos la llave pública.

> [!WARNING]
> Se sube únicamente la llave **pública** (`id_rsa.pub`). La llave **privada** (`id_rsa`, sin la extensión `.pub`) nunca debe copiarse, compartirse ni subirse a ningún sitio: es la que demuestra tu identidad.

**4.** Una vez registrada, DigitalOcean muestra la **huella** (*fingerprint*) de la llave. Se necesitará más adelante en el archivo de Terraform.

---

## Parte C: Instalar Terraform en RHEL

**1.** Instalamos las utilidades para administrar repositorios y agregamos el repositorio oficial de HashiCorp:

```bash
sudo dnf install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
```

**2.** Instalamos Terraform y verificamos la versión:

```bash
sudo dnf install -y terraform
terraform -version
```

---

## Parte D: Crear el proyecto de Terraform

**1.** Creamos una carpeta para el proyecto y el archivo principal:

```bash
mkdir ~/terraform-digitalocean
cd ~/terraform-digitalocean
sudo nano main.tf
```

**2.** Declaramos el proveedor de DigitalOcean y una variable para el token:

```hcl
terraform {
  required_providers {
    digitalocean = {
      source  = "digitalocean/digitalocean"
      version = "~> 2.0"
    }
  }
}

provider "digitalocean" {
  token = var.do_token
}

variable "do_token" {}
```

| Bloque | Función |
|---|---|
| `terraform { required_providers }` | Indica qué proveedor se necesita y de qué versión (`~> 2.0` acepta 2.x, pero no 3.0) |
| `provider "digitalocean"` | Configura el proveedor; el token se toma de la variable |
| `variable "do_token"` | Declara una variable de entrada, sin valor: se le asigna en otro archivo |

**3.** Guardamos el token en un archivo de variables, **separado** del código:

```bash
sudo nano terraform.tfvars
```

```hcl
do_token = "TU_TOKEN_DE_DIGITALOCEAN"
```

> [!WARNING]
> Aquí se escribe el token real, **en texto plano**. Por eso este archivo es el que más cuidado exige: no se sube a repositorios, no se comparte y no aparece en capturas. En este README se muestra el marcador `TU_TOKEN_DE_DIGITALOCEAN`.

> [!TIP]
> Alternativas más seguras para no dejar el token en un archivo: exportarlo como variable de entorno (`export TF_VAR_do_token="..."`, que Terraform lee automáticamente) o declarar la variable con `sensitive = true` para que no se imprima en la salida de Terraform.

**4.** Inicializamos el proyecto. Terraform descarga el proveedor de DigitalOcean:

```bash
sudo terraform init
```

> [!NOTE]
> `terraform init` crea la carpeta `.terraform/` (con el proveedor descargado) y el archivo `.terraform.lock.hcl`, que fija las versiones exactas utilizadas. Este último sí se acostumbra a versionar; la carpeta `.terraform/` no.

---

## Parte E: Definir el Droplet

**1.** Volvemos a abrir `main.tf` y agregamos al final el recurso que describe la VM:

```bash
sudo nano main.tf
```

```hcl
resource "digitalocean_droplet" "os3vm" {
  image    = "ubuntu-22-04-x64"
  name     = "OS3vm"
  region   = "nyc1"
  size     = "s-1vcpu-1gb"
  ssh_keys = ["TU_FINGERPRINT_DE_LA_LLAVE"]
}
```

| Argumento | Significado |
|---|---|
| `digitalocean_droplet` | Tipo de recurso: una VM de DigitalOcean |
| `"os3vm"` | Nombre **interno** del recurso dentro de Terraform |
| `image` | Sistema operativo del Droplet |
| `name` | Nombre que tendrá la VM en el panel de DigitalOcean |
| `region` | Centro de datos donde se crea |
| `size` | Plan de recursos (vCPU y memoria) |
| `ssh_keys` | Llaves SSH autorizadas para entrar, indicadas por su huella o su ID |

La huella se copia desde **Settings → Security** de DigitalOcean (donde se registró la llave) y reemplaza al marcador `TU_FINGERPRINT_DE_LA_LLAVE`.

---

## Parte F: Validar y desplegar

**1.** Validamos que la sintaxis y la configuración sean correctas:

```bash
sudo terraform validate
```

**2.** Desplegamos la máquina virtual:

```bash
sudo terraform apply
```

Terraform muestra el **plan**: todo lo que va a crear (en este caso, un recurso `digitalocean_droplet.os3vm`). Para continuar, pide confirmar escribiendo `yes`. Después crea el Droplet a través de la API de DigitalOcean y avisa cuando termina.

> [!TIP]
> Si se quiere **revisar sin ejecutar**, `terraform plan` muestra el mismo plan sin crear nada. Es una buena costumbre ejecutarlo antes de `apply`, sobre todo en infraestructuras que ya existen, para ver qué cambiaría.

---

## Parte G: Verificar y conectarse

**1.** En el panel de DigitalOcean, comprobamos que el Droplet `OS3vm` aparece creado y activo.

**2.** Nos conectamos por SSH, reemplazando `DIRECCION_IP` por la IP pública del Droplet (se ve en el panel):

```bash
ssh root@DIRECCION_IP
```

Como la llave pública se registró y se indicó en `ssh_keys`, la conexión se establece **sin contraseña**.

> [!NOTE]
> Los Droplets se crean con acceso por SSH como `root`. En un servidor expuesto a Internet conviene crear un usuario sin privilegios y deshabilitar el acceso directo de `root`, como se hizo en la [práctica 06](../06-ssh-password-firewall-hardening).

---

## Parte H: Eliminar los recursos

Este paso **no formaba parte de los comandos originales de la práctica**, pero es la forma correcta de terminarla.

**1.** Terraform sabe qué creó, así que puede eliminarlo todo con un solo comando:

```bash
terraform destroy
```

Muestra lo que va a eliminar y pide confirmación (`yes`). Al terminar, el Droplet desaparece del panel y deja de generar cargos.

> [!NOTE]
> `destroy` solo elimina lo que está en el **estado** de Terraform (`terraform.tfstate`). Si se borra ese archivo, Terraform "olvida" lo que creó y ya no puede eliminarlo: el Droplet seguiría existiendo (y cobrando) hasta eliminarlo a mano desde el panel.

---

## Archivo .gitignore recomendado

Si este proyecto se sube a un repositorio, este `.gitignore` evita publicar secretos y archivos generados:

```gitignore
# Secretos y variables
*.tfvars
*.tfvars.json

# Estado de Terraform (puede contener datos sensibles)
*.tfstate
*.tfstate.*

# Archivos generados
.terraform/
crash.log
```

---

## Demostración en video

Esta práctica cuenta con una demostración en video donde se muestra el proceso completo del laboratorio.

**Video de la práctica:** [Ver demostración en YouTube](https://www.youtube.com/watch?v=56nIlibxI9o&list=PLIJEt4hLYnOUtlnO_OsQ_hoxLPtBdWPQE&index=4)

---

## Referencia de comandos

| Comando | Función |
|---|---|
| `terraform -version` | Muestra la versión instalada |
| `terraform init` | Inicializa el proyecto y descarga los proveedores |
| `terraform validate` | Comprueba que la configuración sea sintácticamente válida |
| `terraform plan` | Muestra qué cambios haría, sin aplicarlos |
| `terraform apply` | Crea o modifica la infraestructura según el código |
| `terraform destroy` | Elimina toda la infraestructura gestionada por el proyecto |
| `terraform fmt` | Da formato estándar a los archivos `.tf` |
| `ssh root@<IP>` | Se conecta al Droplet por SSH |

---

## Solución de problemas frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| `Error: Unable to authenticate you` | El token es incorrecto, venció o fue revocado | Generar un token nuevo y actualizar `terraform.tfvars` |
| `terraform init` no descarga el proveedor | Sin conexión a Internet, o el nombre del proveedor está mal escrito | Revisar `source = "digitalocean/digitalocean"` y la conectividad |
| `Error: No value for required variable` | Terraform no encuentra `do_token` | Verificar que `terraform.tfvars` esté en la misma carpeta que `main.tf`, o exportar `TF_VAR_do_token` |
| Error con `ssh_keys` | La huella o el ID de la llave no existe en DigitalOcean | Copiar la huella exacta desde Settings → Security |
| `terraform validate` informa errores | Llaves, comillas o argumentos mal escritos en `main.tf` | Revisar la línea que indica el mensaje |
| `Permission denied (publickey)` al hacer `ssh` | La llave privada local no corresponde a la registrada | Verificar con `ssh -i ~/.ssh/id_rsa root@<IP>` que se use la llave correcta |
| El Droplet sigue existiendo tras borrar la carpeta del proyecto | Se perdió el estado y Terraform ya no lo reconoce | Eliminarlo manualmente desde el panel de DigitalOcean |
| Se siguen generando cargos | El Droplet no se eliminó | Ejecutar `terraform destroy`, o eliminarlo desde el panel |

---

[← Volver al laboratorio](../README.md)
