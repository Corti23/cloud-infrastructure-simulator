<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-dark.svg" alt="Simulador de infraestructura cloud — Proyecto académico de sistemas distribuidos">
</picture>

<p align="center"><a href="README.md">English</a> · <strong>Español</strong></p>

# Simulador de infraestructura cloud

Aplicación de microservicios desarrollada en Java que simula el aprovisionamiento de recursos de computación y almacenamiento en un centro de procesamiento de datos (CPD). Ofrece una API REST y una interfaz web de gestión, coordina las actualizaciones del ciclo de vida de los recursos mediante RabbitMQ y almacena su estado en MySQL.

**Proyecto académico en equipo · Universidad Rey Juan Carlos**

El proyecto original, los comentarios del código y los artefactos de diseño están principalmente en español.

> Se trata de una simulación educativa local. No aprovisiona máquinas virtuales reales, discos físicos ni recursos de una nube pública.

## Tecnologías utilizadas

**Backend y persistencia**

<img src="assets/badges/java.svg" alt="Java 17" height="30"> <img src="assets/badges/spring-boot.svg" alt="Spring Boot 3.2.5" height="30"> <img src="assets/badges/rest-apis.svg" alt="REST APIs" height="30"> <img src="assets/badges/jpa.svg" alt="Spring Data JPA" height="30"> <img src="assets/badges/mysql.svg" alt="MySQL 8.0" height="30">

**Mensajería e infraestructura**

<img src="assets/badges/rabbitmq.svg" alt="RabbitMQ" height="30"> <img src="assets/badges/docker.svg" alt="Docker" height="30"> <img src="assets/badges/compose.svg" alt="Docker Compose" height="30"> <img src="assets/badges/haproxy.svg" alt="HAProxy" height="30">

**Compilación, interfaz y pruebas de la API**

<img src="assets/badges/maven.svg" alt="Maven" height="30"> <img src="assets/badges/html5.svg" alt="HTML" height="30"> <img src="assets/badges/javascript.svg" alt="JavaScript" height="30"> <img src="assets/badges/postman.svg" alt="Postman" height="30">

## Funcionalidades principales

- Solicitar una instancia de computación simulada indicando su nombre, memoria, núcleos de CPU y un disco SSD o HDD asociado.
- Coordinar de forma asíncrona las transiciones de estado de discos e instancias mediante RabbitMQ.
- Listar y consultar recursos mediante endpoints REST, con paginación y filtrado opcional por estado.
- Eliminar instancias y liberar su disco asociado; impedir la eliminación de discos en estado `ASSIGNED`.
- Gestionar recursos mediante un panel web sencillo e inspeccionar mensajes a través de RabbitMQ Management.
- Ejecutar la aplicación y su infraestructura de soporte mediante Docker Compose.

## Capturas de pantalla

El panel web incluye un formulario de creación de instancias, una tabla de instancias existentes y otra de discos existentes. Los administradores pueden eliminar instancias y discos que ya no estén asignados. La documentación original de la interfaz describe la eliminación de discos en estado `UNASSIGNED`; el comportamiento de la API se documenta por separado más adelante.

### Creación de instancias

<img src="READMEImages/CreateInstance.PNG" alt="Captura original del formulario de creación de instancias" width="1000">

### Gestión de instancias y discos

<img src="READMEImages/ListAndDeleteInstancesAndDisks.PNG" alt="Captura original de los listados de instancias y discos y sus controles de eliminación" width="1000">

## Arquitectura del sistema

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
  <img src="assets/architecture-dark.svg" alt="El navegador envía peticiones HTTP a través de HAProxy al servicio API, que almacena el estado en MySQL e intercambia mensajes de petición y estado con los servicios de discos e instancias mediante RabbitMQ.">
</picture>

| Componente | Responsabilidad |
| --- | --- |
| Servicio API | Controladores REST, interfaz web estática, orquestación del flujo y persistencia |
| Servicio de discos | Simula el aprovisionamiento de discos y publica mensajes de estado |
| Servicio de instancias | Simula el aprovisionamiento de computación y genera una IP privada ficticia |
| RabbitMQ | Colas asíncronas de peticiones y estados |
| MySQL | Base de datos compartida para persistir el estado de instancias y discos |
| HAProxy | Proxy inverso HTTP y comprobación de salud de la API; actualmente configurado con un backend |

El diagrama destaca las interacciones activas de la aplicación. Los tres servicios Spring configuran el acceso a la misma base de datos MySQL, mientras que la API se encarga de persistir los estados de los recursos mostrados en el flujo. HAProxy utiliza una configuración round-robin, pero el despliegue suministrado solo contiene una réplica de la API.

### Flujo de aprovisionamiento de una instancia

```mermaid
sequenceDiagram
    actor Client as Cliente
    participant API as Servicio API
    participant DB as MySQL
    participant MQ as RabbitMQ
    participant Disk as Servicio de discos
    participant VM as Servicio de instancias
    Client->>API: POST /instances
    API->>DB: Guardar registros de disco e instancia
    API->>MQ: disk-requests
    API-->>Client: HTTP 200 + ID de instancia
    MQ->>Disk: Consumir petición de disco
    loop Ciclo de vida simulado del disco
        Disk->>MQ: disk-statuses
        MQ->>API: Actualizar estado del disco
        API->>DB: Guardar estado del disco
    end
    Note over API,Disk: Disco pasa a ASSIGNED
    API->>MQ: instance-requests
    API->>DB: Establecer STARTING
    MQ->>VM: Consumir petición de instancia
    loop Ciclo de vida simulado de la instancia
        VM->>MQ: instance-statuses
        MQ->>API: Actualizar estado e IP de la instancia
        API->>DB: Guardar estado de instancia
    end
    Client->>API: GET /instances/{id}
    API-->>Client: Estado de instancia e IP simulada
```

El aprovisionamiento del disco publica `REQUESTED`, `INITIALIZING` y `ASSIGNED` aproximadamente a los 0, 5 y 15 segundos. Una vez asignado el disco, el aprovisionamiento de la instancia publica `BUILDING_DISK`, `STARTING`, `INITIALIZING`, `ASSIGNING_IP` y finalmente `RUNNING` (con una IP privada generada) durante unos 20 segundos adicionales. Son eventos programados de la simulación, no operaciones de infraestructura real ni tiempos de finalización garantizados.

| Cola de RabbitMQ | Productor → Consumidor |
| --- | --- |
| `disk-requests` | API → Servicio de discos |
| `disk-statuses` | Servicio de discos → API |
| `instance-requests` | API → Servicio de instancias |
| `instance-statuses` | Servicio de instancias → API |

## Modelo de datos y diseño de clases

Los siguientes diagramas son los artefactos de diseño originales elaborados por el equipo. Se conservan como parte de la documentación académica del proyecto y complementan la arquitectura de ejecución anterior.

### Diagrama entidad-relación

<img src="READMEImages/DiagramaER_BBDD.png" alt="Diagrama entidad-relación original de la base de datos" width="1000">

[Abrir el diagrama de base de datos a resolución completa](READMEImages/DiagramaER_BBDD.png)

### Diagrama UML de clases

<img src="READMEImages/ClassDiagram.jpeg" alt="Diagrama UML de clases original" width="1000">

[Abrir el diagrama de clases a resolución completa](READMEImages/ClassDiagram.jpeg)

## Instalación y ejecución

### Requisitos previos

- Git
- Docker Engine o Docker Desktop con Docker Compose v2
- Puertos disponibles en el equipo: 80, 3307, 5672 y 15672

### Opción A — Ejecutar las imágenes configuradas

```bash
git clone https://github.com/Corti23/cloud-infrastructure-simulator.git
cd cloud-infrastructure-simulator
docker compose up -d
docker compose ps
```

El archivo Compose original hace referencia a las imágenes `victorcortinas/api`, `victorcortinas/disk` y `victorcortinas/instance`. Esta opción requiere que dichas imágenes sean accesibles (o que ya estén disponibles localmente).

### Opción B — Construir la aplicación desde el repositorio

Desde la raíz del repositorio clonado, construye las tres imágenes utilizando las etiquetas que espera Compose:

```bash
docker build -t victorcortinas/api ./api
docker build -t victorcortinas/disk ./disk
docker build -t victorcortinas/instance ./instance
docker compose pull mysql rabbitmq haproxy
docker compose up -d --pull never
```

El comando pull descarga las tres imágenes de infraestructura. Los Dockerfiles realizan compilaciones multietapa con Maven y Java 17; omiten los tests durante el empaquetado. No es necesario publicar las imágenes en Docker Hub ni instalar Java por separado en el equipo.

| Servicio | Acceso local |
| --- | --- |
| Panel web y API | http://localhost |
| RabbitMQ Management | http://localhost:15672 |
| MySQL | localhost:3307 |
| RabbitMQ AMQP | localhost:5672 |

Espera a que se inicialicen los servicios. Para diagnosticar problemas localmente:

```bash
docker compose logs -f api disk instance rabbitmq
docker compose down
```

El volumen con nombre de MySQL se conserva al ejecutar `docker compose down`. Utiliza `docker compose down -v` únicamente cuando quieras reiniciar la base de datos eliminando sus datos.

> La configuración suministrada contiene credenciales de desarrollo y expone puertos de infraestructura. Utilízala únicamente en un entorno local de confianza; no la despliegues públicamente tal como está.

### Opcional — Publicar imágenes de contenedores personalizadas

La documentación original del proyecto incluía también la publicación en Docker Hub. No es necesaria para la ejecución local. Si mantienes tus propias imágenes en un registro, inicia sesión con `docker login`, construye las tres imágenes como se ha descrito anteriormente utilizando etiquetas de tu propio espacio de nombres y ejecuta `docker push <your-image-tag>` para cada imagen. Actualiza las referencias a las imágenes en `docker-compose.yml`. Publica únicamente en un espacio de nombres del registro que controles.

## Referencia de la API

URL base: `http://localhost`

| Método | Endpoint | Comportamiento |
| --- | --- | --- |
| GET | `/instances` | Listado paginado de instancias; parámetros opcionales `status`, `page`, `size`, `sort` |
| GET | `/instances/{id}` | Consultar una instancia, incluido su disco asociado |
| POST | `/instances` | Solicitar una instancia y su disco asociado; devuelve HTTP 200 con el ID como texto |
| DELETE | `/instances/{id}` | Eliminar una instancia y establecer el estado de su disco en `UNASSIGNED` |
| GET | `/disks` | Listado paginado de discos; parámetros opcionales `status`, `page`, `size`, `sort` |
| GET | `/disks/{id}` | Consultar un disco |
| POST | `/disks` | Crear un registro de disco en estado `REQUESTED`; HTTP 201 y cabecera `Location` |
| DELETE | `/disks/{id}` | Eliminar un disco salvo que esté `ASSIGNED` (HTTP 409) |

Los recursos inexistentes devuelven HTTP 404 en las operaciones correspondientes de consulta o eliminación. Una petición de creación de disco con tamaño no positivo o sin tipo devuelve HTTP 400.

### Solicitar una instancia

```bash
curl -X POST http://localhost/instances \
  -H 'Content-Type: application/json' \
  -d '{"name":"Demo-Instance","memory":8,"cores":4,"diskSize":50,"diskType":"HDD"}'
```

Copia el ID de la instancia devuelto y consulta periódicamente su estado:

```bash
curl http://localhost/instances/REPLACE_WITH_INSTANCE_ID
curl 'http://localhost/instances?status=RUNNING&page=0&size=10'
```

Sustituye `REPLACE_WITH_INSTANCE_ID` por el ID real. En condiciones locales normales, espera unos 35 segundos para las transiciones programadas del disco y la instancia. Actualmente, `POST /disks` almacena un registro de disco independiente sin publicar una solicitud de aprovisionamiento; el flujo asíncrono del disco se activa mediante `POST /instances`.

## Estructura del proyecto

```text
.
├── api/                        # API REST, orquestación, persistencia, interfaz web
├── disk/                       # Simulador de aprovisionamiento de discos
├── instance/                   # Simulador de aprovisionamiento de instancias
├── docker-compose.yml          # Despliegue local de seis contenedores
├── haproxy.cfg                 # Configuración del proxy inverso
├── api.postman_collection.json # Peticiones manuales a la API
├── READMEImages/               # Capturas y diagramas originales
└── assets/                     # Recursos gráficos del portfolio
```

## Pruebas y verificación

### Configuración de Postman

1. Inicia los servicios mediante Docker Compose.
2. Abre Postman y selecciona **Import**.
3. Selecciona `api.postman_collection.json` del repositorio.
4. Abre la colección **CPD API**.


Importa [api.postman_collection.json](api.postman_collection.json) en Postman. La colección contiene ocho peticiones que cubren la creación, consulta, listado y eliminación de instancias y discos. Sustituye los marcadores de ID por los identificadores reales de los recursos.

Prueba básica manual recomendada:

1. Inicia los servicios y lista las instancias y discos existentes.
2. Crea una instancia, copia su ID y consulta periódicamente su estado hasta que alcance `RUNNING` con una IP simulada.
3. Consulta el disco asociado y verifica que está en estado `ASSIGNED`.
4. Intenta eliminar el disco asignado y verifica que devuelve HTTP 409.
5. Elimina la instancia, verifica que el disco pasa a `UNASSIGNED` y después elimina el disco.
6. Crea un disco independiente y verifica que se almacena como `REQUESTED`.

Para comprobar las transiciones de estado tras un `POST`, consulta el endpoint `GET` correspondiente cada pocos segundos. RabbitMQ Management está disponible localmente en http://localhost:15672 (la configuración original utiliza la cuenta de desarrollo predeterminada `guest`).

Cada módulo Spring Boot contiene un test básico `contextLoads`. La colección de Postman suministrada es una colección de peticiones manuales, no una suite de aserciones automatizadas. La compilación de Docker omite los tests; las pruebas exhaustivas de integración y de extremo a extremo quedan como trabajo futuro.

## Equipo y contribuciones

Desarrollado en equipo como proyecto académico de sistemas distribuidos / CPD. Las contribuciones que se detallan a continuación se basan en la documentación original del proyecto.

Coordinación del equipo: [Tablero de incidencias de GitHub](https://github.com/Corti23/cloud-infrastructure-simulator/issues).

| Integrante | Responsabilidades principales |
| --- | --- |
| [Marco Cerejido Gutiérrez](https://github.com/MarcoCerejido) | Entidades, modelos, DTO y configuración |
| [Victor Cortinas Ruiz](https://github.com/Corti23) | Controladores REST, comunicación entre servicios con RabbitMQ y Docker Compose |
| [Gonzalo de la Casa Paredes](https://github.com/GonzaloCasaParedes) | Repositorios, servicios y verificación de Docker y de la API |
| [Alejandro Olías Núñez](https://github.com/Alejandro-ON) | Listeners de mensajes, configuración de aplicaciones, excepciones de API e interfaz web |

### Mis contribuciones — Víctor Cortinas Ruiz

- Desarrollo de los controladores REST de [instancias](api/src/main/java/com/cpd/api/controller/InstanceController.java) y [discos](api/src/main/java/com/cpd/api/controller/DiskController.java).
- Participación en la comunicación asíncrona entre servicios mediante RabbitMQ, incluyendo la [configuración de mensajería de la API](api/src/main/java/com/cpd/api/config/RabbitMQConfig.java) y la [configuración de mensajería de discos](disk/src/main/java/com/cpd/disk/config/RabbitMQConfig.java).
- Configuración de [Docker Compose](docker-compose.yml) para coordinar los servicios de la aplicación y la infraestructura.

### Registro detallado de contribuciones

A continuación se conservan los cinco commits seleccionados y las cinco referencias a archivos de código fuente originales de cada integrante. Despliega cada apartado para consultar las evidencias.

<details>
<summary><strong>Marco Cerejido — commits destacados y archivos de código fuente</strong></summary>

**Commits destacados:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/709580395e8509202fff7dc1b8b664dc88ced8c0) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/e134d2e90b844994305a8eb40d138a212f65fa09) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/61e828574edd589c6f89f22f2550e1862f5bc41b) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/57134f7cb348089dad938ad7380551ab74cedc15) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/7933de8aa3447e32006ba1bf1debad0b32139db7)

**Archivos de código fuente:**

- [haproxy.cfg](haproxy.cfg)
- [InstanceResponse.java](api/src/main/java/com/cpd/api/dto/InstanceResponse.java)
- [CreateInstanceRequest.java](api/src/main/java/com/cpd/api/dto/CreateInstanceRequest.java)
- [Instance.java](api/src/main/java/com/cpd/api/model/Instance.java)
- [DiskEntity.java](api/src/main/java/com/cpd/api/entity/DiskEntity.java)

</details>

<details>
<summary><strong>Gonzalo de la Casa Paredes — commits destacados y archivos de código fuente</strong></summary>

**Commits destacados:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/56bcd776f07aadfa917af697f70978cf8118cc13) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/0d10a7b9e69bce991aeef2829299012f798c96ed) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/d772384f25e337ada46b25bd26a051d1b2a33c46) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/7b83ed2693f10236d1922e5942e3de16e2d81702) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/019fbbd95bf58bb0c3749da852a7b89dce4bdf6f)

**Archivos de código fuente:**

- [api.postman_collection.json](api.postman_collection.json)
- [InstanceService.java](api/src/main/java/com/cpd/api/services/InstanceService.java)
- [DiskService.java](disk/src/main/java/com/cpd/disk/service/DiskService.java)
- [InstanceService.java](instance/src/main/java/com/cpd/instance/service/InstanceService.java)
- [Dockerfile](api/Dockerfile)

</details>

<details>
<summary><strong>Alejandro Olías Núñez — commits destacados y archivos de código fuente</strong></summary>

**Commits destacados:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/6fd2a755828905869db12de5ec22e7be9af1c3f7) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/a89c035476436f93e1d5780051348a6f9953b17b) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/31e8d82ef9483ec50345ea0cf7b6ae04aa99ba76) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/382ad2c2b9ce2a376c601711e2b6455363956e53) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/8522e25a1415bf2c6f11639f138b119af58420b5)

**Archivos de código fuente:**

- [DiskStatusListener.java](api/src/main/java/com/cpd/api/listener/DiskStatusListener.java)
- [InstanceStatusListener.java](api/src/main/java/com/cpd/api/listener/InstanceStatusListener.java)
- [DiskRequestListener.java](disk/src/main/java/com/cpd/disk/listener/DiskRequestListener.java)
- [InstanceRequestListener.java](instance/src/main/java/com/cpd/instance/listener/InstanceRequestListener.java)
- [GlobalExceptionHandler.java](api/src/main/java/com/cpd/api/exception/GlobalExceptionHandler.java)

</details>

<details>
<summary><strong>Víctor Cortinas Ruiz — commits destacados y archivos de código fuente</strong></summary>

**Commits destacados:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/1fcfc4582eee0efd6961ea80b85b753990aed9c1) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/3a8810a791e8e5026530af660b280ec52843b949) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/27e1da5a4dd4f388d26d7c7a13cbe3f06452b1e6) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/129644941f03dc9cb43ed73d96f46bdcd9f4284c) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/2e115d45e2fede8a2f7bcb370e07014ac0a1a342)

**Archivos de código fuente:**

- [docker-compose.yml](docker-compose.yml)
- [DiskController.java](api/src/main/java/com/cpd/api/controller/DiskController.java)
- [InstanceController.java](api/src/main/java/com/cpd/api/controller/InstanceController.java)
- [RabbitMQConfig.java](api/src/main/java/com/cpd/api/config/RabbitMQConfig.java)
- [RabbitMQConfig.java](disk/src/main/java/com/cpd/disk/config/RabbitMQConfig.java)

</details>

## Aprendizajes de ingeniería y próximos pasos

Este proyecto aporta experiencia práctica en la descomposición en servicios, mensajería asíncrona, modelado del ciclo de vida de recursos y despliegues con contenedores. Su alcance actual es educativo y no está preparado para producción.

Posibles mejoras:

- Construir las imágenes de aplicación directamente mediante Compose y añadir comprobaciones fiables de disponibilidad de las dependencias.
- Mejorar la consistencia del aprovisionamiento con transacciones, idempotencia, colas duraderas y gestión de reintentos y mensajes no procesables (dead-letter); reutilizar y cerrar correctamente los recursos de planificación de tareas.
- Alinear la creación de discos independientes, las reglas de eliminación y la gestión de respuestas del frontend con el comportamiento de la API.
- Añadir pruebas automatizadas de integración, integración continua (CI), logs estructurados y métricas.
- Externalizar las credenciales de desarrollo, restringir los puertos expuestos e incorporar autenticación y autorización antes de cualquier despliegue remoto.
- Explorar la separación de datos por servicio, múltiples réplicas de la API y un despliegue cloud controlado.

---

<p align="center">Ingeniería de software · Sistemas distribuidos · Computación en la nube</p>
