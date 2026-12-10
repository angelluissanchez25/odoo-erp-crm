# Despliegue de Odoo ERP-CRM con Docker Compose

**Módulo:** Sistemas de Gestión Empresarial (0491) · 2.º DAM  
**Unidad:** UD02 – Implantación de sistemas ERP-CRM  
**Fecha de la práctica:** 10/12/2026

## 1. Visión general y alcance

El objetivo de esta práctica es desplegar Odoo Community mediante Docker Compose y documentar el proceso para que otro técnico pueda reproducir la instalación, verificar el funcionamiento y resolver incidencias. Se utiliza una arquitectura cliente/servidor contenerizada en un entorno local de pruebas.

| Componente | Configuración |
|---|---|
| ERP-CRM | Odoo Community 17.0 (`odoo:17.0`), LGPL-3.0 |
| SGBD | PostgreSQL 15 (`postgres:15`), PostgreSQL License |
| Base de datos | `odoo_sge` |
| Acceso web | `http://127.0.0.1:8070` |
| Módulos | CRM, Ventas, Compras, Inventario y Facturación |

Las versiones indicadas son las etiquetas de las imágenes utilizadas, no versiones exactas de parche. Para registrar las versiones efectivas y los identificadores de las imágenes se pueden ejecutar:

```powershell
docker compose exec odoo odoo --version
docker compose exec db postgres --version
docker image inspect odoo:17.0 postgres:15 --format '{{.Id}} {{json .RepoDigests}}'
```

## 2. Prerrequisitos del sistema

Para esta práctica se recomienda un equipo de 64 bits con cuatro núcleos lógicos, 8 GB de RAM, 20 GB libres, virtualización habilitada y conexión a Internet para descargar las imágenes. Son recomendaciones orientativas, no mínimos oficiales medidos.

| Software | Versión observada |
|---|---|
| Windows | Windows 11 Pro 26H2, compilación 26300.10248 |
| Docker (CLI) | 29.7.2 |
| Docker Compose | v5.3.1 |
| PowerShell | 5.1 |
| Docker Desktop | Instalado; versión de la aplicación no registrada |

Debe estar libre el puerto TCP 8070 del anfitrión. Odoo utiliza 8069 dentro del contenedor y PostgreSQL utiliza 5432 en la red interna. No es necesario publicar estos dos últimos puertos en Windows.

```powershell
docker --version
docker compose version
docker ps
winver
```

![Comprobación del entorno](docs/capturas/01-entorno.png)

## 3. Arquitectura y estructura del proyecto

El navegador actúa como cliente ligero. Odoo procesa las reglas de negocio y PostgreSQL almacena los datos de forma centralizada. Ambos servicios se comunican mediante la red predeterminada de Compose (`odoo-erp-crm_default`). No se han utilizado servicios auxiliares.

```mermaid
flowchart TD
    A[Cliente: navegador] -->|HTTP 127.0.0.1:8070| B[Odoo 17 - puerto 8069]
    subgraph Docker Compose
        B -->|Red interna - 5432| C[PostgreSQL 15]
        B --> D[(odoo-data)]
        C --> E[(postgres-data)]
    end
```

| Volumen | Ruta dentro del contenedor | Función |
|---|---|---|
| `odoo-data` | `/var/lib/odoo` | Filestore y datos persistentes de Odoo |
| `postgres-data` | `/var/lib/postgresql/data` | Datos de PostgreSQL |

Estructura del proyecto local:

```text
odoo-erp-crm/
├── addons/                 # Módulos personalizados
│   └── .gitkeep
├── backups/                # Copias privadas (no versionadas)
├── config/
│   ├── odoo.conf           # Configuración privada
│   └── odoo.conf.example   # Plantilla pública
├── docs/
│   └── capturas/           # Evidencias de la práctica
├── .env                    # Variables privadas
├── .env.example            # Plantilla de variables
├── .gitignore              # Exclusiones de Git
├── docker-compose.yml      # Definición de servicios
└── README.md               # Documentación
```

![Estructura inicial](docs/capturas/02-estructura.png)

El archivo `docker-compose.yml` define los servicios `odoo` y `db`, sus imágenes, variables de entorno, volúmenes y política de reinicio `unless-stopped`. El montaje de `odoo.conf` es de solo lectura y `addons/` se monta en `/mnt/extra-addons`. La directiva `depends_on` establece el orden de arranque, pero no garantiza por sí sola que la base de datos esté lista.

## 4. Configuración previa y variables

El archivo `.env.example` sirve de plantilla para crear `.env`.

| Variable | Propósito | Ejemplo | Obligatoria para esta configuración |
|---|---|---|---|
| `ODOO_VERSION` | Etiqueta de Odoo | `17.0` | Sí |
| `POSTGRES_VERSION` | Etiqueta de PostgreSQL | `15` | Sí |
| `POSTGRES_DB` | Base inicial de PostgreSQL | `postgres` | Sí |
| `POSTGRES_USER` | Usuario de conexión | `odoo` | Sí |
| `POSTGRES_PASSWORD` | Contraseña de conexión | `CHANGE_ME` | Sí |
| `ODOO_PORT` | Puerto externo | `8070` | Sí |

Compose transmite a Odoo las variables `HOST=db`, `USER` y `PASSWORD` a partir de la configuración indicada. La contraseña debe coincidir con la de PostgreSQL. Cambiarla en `.env` después de inicializar el volumen no modifica automáticamente la contraseña almacenada en PostgreSQL.

Directivas de `config/odoo.conf`:

| Directiva | Valor | Función |
|---|---|---|
| `admin_passwd` | Contraseña privada | Administración de bases de datos |
| `addons_path` | `/mnt/extra-addons` | Ruta de módulos adicionales |
| `data_dir` | `/var/lib/odoo` | Directorio de datos |
| `http_port` | `8069` | Puerto HTTP interno |
| `list_db` | `True` inicialmente; `False` al finalizar | Control del listado y gestor de bases de datos |
| `dbfilter` | `^odoo_sge$` al finalizar | Selección de la base autorizada |
| `log_level` | `info` | Nivel de registro |

La plantilla permite la creación inicial de la base. No se deben publicar las contraseñas reales.

## 5. Procedimiento de instalación

### 5.1. Obtener y configurar el proyecto

Abrir Docker Desktop y ejecutar desde PowerShell:

```powershell
git clone https://github.com/angelluissanchez25/odoo-erp-crm.git
cd odoo-erp-crm
Copy-Item .env.example .env
Copy-Item config/odoo.conf.example config/odoo.conf
New-Item -ItemType Directory -Force backups | Out-Null
notepad .env
notepad config/odoo.conf
```

Sustituir `CHANGE_ME` en ambos archivos por contraseñas fuertes y diferentes. Verificar que Docker Desktop puede acceder a la carpeta del proyecto y que los archivos montados son legibles por el contenedor. No se requirió un ajuste especial de permisos de los montajes durante la instalación inicial.

### 5.2. Arrancar los servicios

```powershell
docker compose config --quiet
docker compose up -d
docker compose ps
```

![Servicios en ejecución](docs/capturas/04-contenedores.png)

### 5.3. Crear la base de datos

Escribir manualmente `http://127.0.0.1:8070` en el navegador. Introducir la contraseña maestra de `odoo.conf`, el nombre `odoo_sge`, un correo de administrador y una contraseña de usuario diferente. Seleccionar Español, España y dejar desactivados los datos de demostración. Pulsar **Create database** e iniciar sesión.

![Formulario de creación](docs/capturas/05-base-datos.png)

![Inicio de sesión inicial](docs/capturas/05b-inicio-sesion.png)

### 5.4. Instalar módulos iniciales

En Aplicaciones, activar CRM, Ventas, Compra, Inventario y Facturación. Volver al menú de aplicaciones después de cada instalación. El menú final confirma la disponibilidad de los módulos.

![Catálogo](docs/capturas/06a-catalogo-aplicaciones.png)

![Módulos instalados](docs/capturas/06-modulos.png)

## 6. Verificación y pruebas funcionales

### 6.1. Verificación técnica

```powershell
docker compose ps
docker compose logs --tail=30 odoo
docker compose exec db pg_isready -U odoo
```

Los dos contenedores aparecieron en estado `Up`, los registros revisados mostraron peticiones HTTP 200 y PostgreSQL respondió `accepting connections`. No se observaron errores en ese extracto de logs.

![Verificación técnica](docs/capturas/17-verificacion-tecnica.png)

### 6.2. Prueba de integración Lead-to-Cash

Se simuló la venta de diez teclados mecánicos a TechNova Solutions. No se realizó una operación comercial ni un cobro real.

| Prueba | Criterio de éxito y resultado observado | Estado |
|---|---|---|
| Contactos | Crear TechNova Solutions | Correcto |
| Producto | TEC-001, almacenable, precio 50 €, coste 30 € | Correcto |
| Inventario inicial | Registrar 100 unidades | Correcto |
| CRM | Oportunidad vinculada al cliente, 500 € esperados | Correcto |
| Presupuesto | 10 unidades, 500 € + 105 € de IVA | Correcto |
| Ventas | Pedido confirmado S00001 | Correcto |
| Entrega | WH/OUT/00001, 10 unidades, estado Hecho | Correcto |
| Inventario final | 90 unidades de stock real | Correcto |
| Facturación | INV/2026/00001 publicada por 605 € | Correcto |
| Cobro | Factura Pagada, saldo pendiente 0 € | Correcto |
| Compras | Pedido y recepción de proveedor | No probado |

**Creación de datos maestros:** en Contactos se creó el cliente y en Inventario se creó el producto, habilitado para compra y venta. Se ajustó la cantidad real a 100 unidades.

![Cliente](docs/capturas/07-cliente.png)
![Producto](docs/capturas/08-producto.png)
![Stock inicial](docs/capturas/09-stock-inicial.png)

**CRM y Ventas:** se creó la oportunidad, se vinculó al cliente y desde ella se generó un presupuesto con diez unidades. Odoo recuperó los datos del contacto y calculó los impuestos. Al confirmar el presupuesto se generó el pedido y su entrega.

![Oportunidad](docs/capturas/10-oportunidad.png)
![Presupuesto](docs/capturas/11-presupuesto.png)
![Pedido confirmado](docs/capturas/12-pedido.png)

**Inventario:** se abrió la entrega desde el pedido y se validaron las diez unidades. El stock disminuyó automáticamente de 100 a 90.

![Entrega pendiente](docs/capturas/13a-entrega-pendiente.png)
![Entrega validada](docs/capturas/13-entrega-validada.png)
![Stock final](docs/capturas/14-stock-final.png)

**Facturación:** desde el pedido se generó y publicó la factura. Después se registró un pago simulado de 605 €, dejando el importe adeudado en cero.

![Factura publicada](docs/capturas/15-factura-publicada.png)
![Factura pagada](docs/capturas/16-factura-pagada.png)

Estas pruebas demuestran la integración nativa entre Contactos, CRM, Ventas, Inventario y Facturación mediante una base de datos compartida. También se comprobó que los datos permanecían disponibles tras detener y arrancar los contenedores.

## 7. Seguridad y control de acceso

Se separaron las contraseñas de PostgreSQL, administración de bases de datos e inicio de sesión. `.gitignore` excluye `.env`, `config/odoo.conf`, `backups/`, `__pycache__/` y `*.pyc`. Las plantillas públicas no contienen secretos reales.

El puerto externo se vincula a `127.0.0.1:8070` y PostgreSQL no publica su puerto. Para cerrar el gestor de bases de datos después de crear `odoo_sge`, se modificó `config/odoo.conf`:

```ini
list_db = False
dbfilter = ^odoo_sge$
```

```powershell
docker compose restart odoo
```

Se comprobó el acceso a `http://127.0.0.1:8070` y la deshabilitación del gestor en `http://127.0.0.1:8070/web/database/manager`.

![Acceso normal](docs/capturas/19-login-seguridad.png)
![Gestor deshabilitado](docs/capturas/20-db-manager-deshabilitado.png)

No se configuró HTTPS porque se trata de un entorno local. En producción se requerirían, entre otras medidas, un proxy inverso con TLS, restricciones de red, credenciales robustas, permisos mínimos, copias protegidas y revisión de seguridad. Las exclusiones de Git no cifran los secretos: se deben proteger también los archivos locales. No publicar capturas con datos personales o credenciales.

## 8. Operación, respaldo y actualización

### 8.1. Administración de servicios

```powershell
docker compose stop
docker compose start
docker compose restart odoo
docker compose ps
```

No utilizar `docker compose down -v` para detener el servicio, ya que elimina los volúmenes persistentes.

### 8.2. Copia de seguridad

La copia debe incluir PostgreSQL y el filestore del mismo momento. Se detuvo Odoo para evitar escrituras durante el respaldo, manteniendo PostgreSQL activo.

```powershell
docker compose stop odoo
docker compose exec db pg_dump -U odoo -Fc -f /tmp/odoo_sge.dump odoo_sge
docker compose cp db:/tmp/odoo_sge.dump ./backups/odoo_sge.dump
docker compose cp odoo:/var/lib/odoo/filestore/odoo_sge ./backups/filestore
docker compose start odoo
tree backups /F
```

Los comandos de copia se realizaron sobre una carpeta de respaldo inicialmente vacía. Se verificó la existencia del archivo `odoo_sge.dump` y de los archivos del filestore. Para nuevas copias se recomienda utilizar directorios fechados, comprobar el resultado de cada comando y almacenar una copia externa protegida. Conservar también la configuración, las versiones de las imágenes y los módulos personalizados necesarios.

### 8.3. Restauración en una base independiente

Se creó `odoo_sge_test` para no sobrescribir la base original. Los siguientes comandos deben ejecutarse con un nombre de base de pruebas que no exista previamente. Si alguno falla, detener el procedimiento y revisar el error.

```powershell
docker compose cp ./backups/odoo_sge.dump db:/tmp/restauracion.dump
docker compose exec db createdb -U odoo odoo_sge_test
docker compose exec db pg_restore -U odoo --exit-on-error -d odoo_sge_test /tmp/restauracion.dump
docker compose exec db psql -U odoo -d odoo_sge_test -c "SELECT name, state, amount_total FROM sale_order;"
```

La consulta devolvió `S00001 | sale | 605.00`.

![Restauración de PostgreSQL](docs/capturas/21-restauracion-bd.png)

Restauración de los archivos y asignación del propietario:

```powershell
docker compose exec -u root odoo mkdir -p /var/lib/odoo/filestore/odoo_sge_test
docker compose cp ./backups/filestore/. odoo:/var/lib/odoo/filestore/odoo_sge_test/
docker compose exec -u root odoo chown -R odoo:odoo /var/lib/odoo/filestore/odoo_sge_test
docker compose exec odoo ls /var/lib/odoo/filestore/odoo_sge_test
```

![Restauración del filestore](docs/capturas/22-restauracion-filestore.png)

Para verificar la copia, se cambió temporalmente `dbfilter` a `^odoo_sge_test$`, se reinició Odoo y se accedió desde una ventana privada. Se comprobó la recuperación del cliente, del stock y de la factura pagada. Al terminar la prueba, se debe recuperar `dbfilter = ^odoo_sge$`, reiniciar Odoo y verificar el acceso original. La comprobación de la copia fue confirmada durante la práctica; no se dispone de una captura específica del acceso web a la base restaurada ni de una comprobación individual de todos los adjuntos.

### 8.4. Procedimiento de actualización (propuesto, no ejecutado)

1. Revisar notas de versión y compatibilidad de imágenes y módulos.
2. Registrar las versiones e identificadores actuales, realizar una copia de seguridad y verificar su restauración.
3. Probar primero la actualización en un entorno aislado con la copia restaurada.
4. Para una actualización compatible dentro de Odoo 17, descargar la imagen y recrear el servicio sin eliminar volúmenes:

```powershell
docker compose pull odoo
docker compose up -d odoo
docker compose logs --tail=50 odoo
```

5. Si un módulo necesita actualización de esquema, detener Odoo y ejecutar la actualización controlada del módulo en un contenedor temporal (sustituir `nombre_modulo` por el nombre técnico real):

```powershell
docker compose stop odoo
docker compose run --rm --no-deps odoo odoo -d odoo_sge -u nombre_modulo --stop-after-init --no-http
docker compose start odoo
```

6. Repetir las pruebas técnicas y funcionales. Ante un fallo, recuperar las imágenes anteriores y restaurar conjuntamente la base de datos y el filestore si se modificaron los datos.

Un cambio de versión mayor de Odoo o PostgreSQL requiere un procedimiento específico de migración, no basta con modificar la etiqueta. No se realizó ninguna actualización real durante la práctica.

## 9. Incidencias y resolución de problemas

| ID | Síntoma | Causa | Solución y verificación |
|---|---|---|---|
| INC-001 | Odoo no arranca; acceso al socket 8069 denegado | Puerto ocupado o reservado: causa concreta no confirmada | Cambiar `ODOO_PORT` a 8070 y ejecutar `docker compose up -d`. Ambos contenedores quedaron `Up`. |
| INC-002 | HTTP 500 al acceder a Odoo y al gestor | El parámetro `utm_source=chatgpt.com` provocó un error de dominio de cookie en localhost, identificado en los logs de Werkzeug | Escribir manualmente la dirección `http://127.0.0.1:8070` sin parámetros. Acceso normal y gestor deshabilitado verificados. |

![INC-001: error de puerto](docs/capturas/03-error-puerto.png)
![INC-002: error HTTP 500](docs/capturas/18-incidencia-localhost-500.png)

Otras incidencias previsibles (no producidas durante la práctica):

| Síntoma | Posible causa | Diagnóstico y solución |
|---|---|---|
| Error de conexión a PostgreSQL | Credenciales incoherentes o servicio no disponible | Revisar `.env`, logs de ambos servicios y `pg_isready`; corregir la configuración sin eliminar datos. |
| Odoo no lee la configuración o adjuntos | Montaje incorrecto o permisos insuficientes | Verificar rutas, acceso de Docker Desktop y propietario de los archivos. |
| No aparece la base de datos | Filtro `dbfilter` incorrecto | Revisar que el nombre coincide con la base existente y reiniciar Odoo. |

## Referencias

- Willman Acosta Lugo, *Despliegue ERP/CRM. Orientaciones para la redacción del despliegue de ERP/CRM*, 09/12/2026. Material docente de la UD02.
- Willman Acosta Lugo, *Arquitecturas de Despliegue, Tipología Modular e Interconexión en Sistemas ERP-CRM*, 2026. Material docente de la UD02.

