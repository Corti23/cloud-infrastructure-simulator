<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-dark.svg" alt="Cloud Infrastructure Simulator — Distributed Systems academic project">
</picture>

<p align="center"><strong>English</strong> · <a href="README.es.md">Español</a></p>

# Cloud Infrastructure Simulator

A Java-based microservices application that simulates compute and storage provisioning in a data centre. It exposes a REST API and a browser-based management interface, coordinating resource lifecycle updates through RabbitMQ and persisting their state in MySQL.

**Academic team project · Rey Juan Carlos University**

The original project, source comments and design artefacts are primarily in Spanish.

> This is a local educational simulation. It does not provision real virtual machines, physical disks or public cloud resources.

## Technology stack

**Backend & persistence**

<img src="assets/badges/java.svg" alt="Java 17" height="30"> <img src="assets/badges/spring-boot.svg" alt="Spring Boot 3.2.5" height="30"> <img src="assets/badges/rest-apis.svg" alt="REST APIs" height="30"> <img src="assets/badges/jpa.svg" alt="Spring Data JPA" height="30"> <img src="assets/badges/mysql.svg" alt="MySQL 8.0" height="30">

**Messaging & infrastructure**

<img src="assets/badges/rabbitmq.svg" alt="RabbitMQ" height="30"> <img src="assets/badges/docker.svg" alt="Docker" height="30"> <img src="assets/badges/compose.svg" alt="Docker Compose" height="30"> <img src="assets/badges/haproxy.svg" alt="HAProxy" height="30">

**Build, interface & API testing**

<img src="assets/badges/maven.svg" alt="Maven" height="30"> <img src="assets/badges/html5.svg" alt="HTML" height="30"> <img src="assets/badges/javascript.svg" alt="JavaScript" height="30"> <img src="assets/badges/postman.svg" alt="Postman" height="30">

## Key features

- Request a simulated compute instance with a name, memory, CPU cores and an associated SSD or HDD.
- Coordinate disk and instance lifecycle transitions asynchronously using RabbitMQ.
- List and retrieve resources through REST endpoints, with pagination and optional status filtering.
- Delete instances and release their associated disk; reject deletion of disks marked `ASSIGNED`.
- Manage resources through a simple web dashboard and inspect messages through RabbitMQ Management.
- Run the application and its supporting infrastructure with Docker Compose.

## Screenshots

The web dashboard provides an instance creation form, a table of existing instances and a table of existing disks. Administrators can delete instances and can delete disks that are no longer assigned. The original interface documentation describes disk deletion for resources in the `UNASSIGNED` state; the API behaviour is documented separately below.

### Instance creation

<img src="READMEImages/CreateInstance.PNG" alt="Original dashboard screenshot showing the instance creation form" width="1000">

### Instance and disk management

<img src="READMEImages/ListAndDeleteInstancesAndDisks.PNG" alt="Original dashboard screenshot showing instance and disk listings and deletion controls" width="1000">

## System architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
  <img src="assets/architecture-dark.svg" alt="Browser sends HTTP requests through HAProxy to the API service, which stores resource state in MySQL and exchanges request and status messages through RabbitMQ with disk and instance services.">
</picture>

| Component | Responsibility |
| --- | --- |
| API service | REST controllers, static web interface, workflow orchestration and persistence |
| Disk service | Simulates disk provisioning and publishes status messages |
| Instance service | Simulates compute provisioning and generates a mock private IP address |
| RabbitMQ | Asynchronous request and status queues |
| MySQL | Shared database for persisted instance and disk state |
| HAProxy | HTTP reverse proxy and API health check; currently configured with one backend |

The diagram highlights active application interactions. All three Spring applications configure access to the same MySQL database, while the API handles the resource-state persistence shown in the workflow. HAProxy uses a round-robin configuration, but the supplied deployment contains only one API replica.

### Instance provisioning workflow

```mermaid
sequenceDiagram
    actor Client
    participant API as API Service
    participant DB as MySQL
    participant MQ as RabbitMQ
    participant Disk as Disk Service
    participant VM as Instance Service
    Client->>API: POST /instances
    API->>DB: Save disk and instance records
    API->>MQ: disk-requests
    API-->>Client: HTTP 200 + instance ID
    MQ->>Disk: Consume disk request
    loop Simulated disk lifecycle
        Disk->>MQ: disk-statuses
        MQ->>API: Update disk status
        API->>DB: Save disk state
    end
    Note over API,Disk: Disk becomes ASSIGNED
    API->>MQ: instance-requests
    API->>DB: Set STARTING
    MQ->>VM: Consume instance request
    loop Simulated instance lifecycle
        VM->>MQ: instance-statuses
        MQ->>API: Update instance status and IP
        API->>DB: Save instance state
    end
    Client->>API: GET /instances/{id}
    API-->>Client: Instance state and simulated IP
```

Disk provisioning publishes `REQUESTED`, `INITIALIZING` and `ASSIGNED` at approximately 0, 5 and 15 seconds. Once the disk is assigned, instance provisioning publishes `BUILDING_DISK`, `STARTING`, `INITIALIZING`, `ASSIGNING_IP` and finally `RUNNING` (with a generated private IP) over approximately 20 further seconds. These are scheduled simulation events, not actual infrastructure operations or guaranteed completion times.

| RabbitMQ queue | Producer → Consumer |
| --- | --- |
| `disk-requests` | API → Disk service |
| `disk-statuses` | Disk service → API |
| `instance-requests` | API → Instance service |
| `instance-statuses` | Instance service → API |

## Data model & class design

The following diagrams are the original design artefacts produced by the project team. They are retained as part of the academic project documentation and complement the runtime architecture above.

### Entity–relationship diagram

<img src="READMEImages/DiagramaER_BBDD.png" alt="Original database entity–relationship diagram" width="1000">

[Open the full-resolution database diagram](READMEImages/DiagramaER_BBDD.png)

### UML class diagram

<img src="READMEImages/ClassDiagram.jpeg" alt="Original UML class diagram" width="1000">

[Open the full-resolution class diagram](READMEImages/ClassDiagram.jpeg)

## Getting started

### Prerequisites

- Git
- Docker Engine or Docker Desktop with Docker Compose v2
- Available host ports: 80, 3307, 5672 and 15672

### Option A — Run the configured images

```bash
git clone https://github.com/Corti23/cloud-infrastructure-simulator.git
cd cloud-infrastructure-simulator
docker compose up -d
docker compose ps
```

The original Compose file references the `victorcortinas/api`, `victorcortinas/disk` and `victorcortinas/instance` images. This option requires those images to be accessible (or already present locally).

### Option B — Build the application from the repository

From the cloned repository root, build the three images using the tags expected by Compose:

```bash
docker build -t victorcortinas/api ./api
docker build -t victorcortinas/disk ./disk
docker build -t victorcortinas/instance ./instance
docker compose pull mysql rabbitmq haproxy
docker compose up -d --pull never
```

The pull command retrieves the three infrastructure images. The Dockerfiles perform multi-stage Maven builds using Java 17; they skip tests during packaging. No Docker Hub push or separate local Java installation is required.

| Service | Local access |
| --- | --- |
| Web dashboard and API | http://localhost |
| RabbitMQ Management | http://localhost:15672 |
| MySQL | localhost:3307 |
| RabbitMQ AMQP | localhost:5672 |

Allow the services to initialise. For local troubleshooting:

```bash
docker compose logs -f api disk instance rabbitmq
docker compose down
```

The MySQL named volume is retained by `docker compose down`. Use `docker compose down -v` only when intentionally resetting the database.

> The supplied configuration contains development credentials and exposes infrastructure ports. Use it only in a trusted local environment; do not deploy it publicly as-is.

### Optional — Publish custom container images

The original project documentation also included Docker Hub publishing. This is not required for local execution. If maintaining your own registry images, sign in with `docker login`, build the three images as described above using tags under your own registry namespace, then run `docker push <your-image-tag>` for each image. Update the image references in `docker-compose.yml` accordingly. Only push to a registry namespace you control.

## API reference

Base URL: `http://localhost`

| Method | Endpoint | Behaviour |
| --- | --- | --- |
| GET | `/instances` | Paginated instance list; optional `status`, `page`, `size`, `sort` |
| GET | `/instances/{id}` | Retrieve an instance, including its associated disk |
| POST | `/instances` | Request an instance and associated disk; returns HTTP 200 with a text ID response |
| DELETE | `/instances/{id}` | Delete an instance and set its disk to `UNASSIGNED` |
| GET | `/disks` | Paginated disk list; optional `status`, `page`, `size`, `sort` |
| GET | `/disks/{id}` | Retrieve a disk |
| POST | `/disks` | Create a disk record in `REQUESTED` state; HTTP 201 and `Location` header |
| DELETE | `/disks/{id}` | Delete a disk unless it is `ASSIGNED` (HTTP 409) |

Missing resources return HTTP 404 for the corresponding lookup or delete operations. A disk creation request with non-positive size or missing type returns HTTP 400.

### Request an instance

```bash
curl -X POST http://localhost/instances \
  -H 'Content-Type: application/json' \
  -d '{"name":"Demo-Instance","memory":8,"cores":4,"diskSize":50,"diskType":"HDD"}'
```

Copy the returned instance ID and poll its state:

```bash
curl http://localhost/instances/REPLACE_WITH_INSTANCE_ID
curl 'http://localhost/instances?status=RUNNING&page=0&size=10'
```

Replace `REPLACE_WITH_INSTANCE_ID` with the actual ID. Allow roughly 35 seconds for the scheduled disk and instance transitions under normal local conditions. `POST /disks` currently persists a standalone disk record without publishing a provisioning request; the asynchronous disk workflow is triggered through `POST /instances`.

## Project structure

```text
.
├── api/                        # REST API, orchestration, persistence, web UI
├── disk/                       # Disk provisioning simulator
├── instance/                   # Compute provisioning simulator
├── docker-compose.yml          # Six-container local deployment
├── haproxy.cfg                 # Reverse proxy configuration
├── api.postman_collection.json # Manual API requests
├── READMEImages/               # Original screenshots and diagrams
└── assets/                     # Portfolio graphics
```

## Testing and verification

### Postman setup

1. Start the Docker Compose stack.
2. Open Postman and select **Import**.
3. Select `api.postman_collection.json` from the repository.
4. Open the **CPD API** collection.


Import [api.postman_collection.json](api.postman_collection.json) into Postman. The collection contains eight requests covering creation, retrieval, listing and deletion of instances and disks. Replace the ID placeholders with actual resource IDs.

Suggested manual smoke test:

1. Start the stack and list existing instances and disks.
2. Create an instance, copy its ID and poll until it reaches `RUNNING` with a simulated IP.
3. Inspect the associated disk and verify that it is `ASSIGNED`.
4. Attempt to delete the assigned disk and verify HTTP 409.
5. Delete the instance, verify the disk becomes `UNASSIGNED`, then delete the disk.
6. Create a standalone disk and verify it is stored as `REQUESTED`.

For status transitions after `POST`, poll the corresponding `GET` endpoint every few seconds. RabbitMQ Management is available locally at http://localhost:15672 (the original configuration uses the default development `guest` account).

Each Spring Boot module contains a basic `contextLoads` test. The supplied Postman collection is a manual request collection, not an automated assertion suite. The Docker build skips tests; comprehensive integration and end-to-end testing remain future work.

## Team and contributions

Developed collaboratively as a Distributed Systems / CPD academic project. Contributions below are based on the original project documentation.

Team coordination: [GitHub issue tracker](https://github.com/Corti23/cloud-infrastructure-simulator/issues).

| Contributor | Main responsibilities |
| --- | --- |
| [Marco Cerejido Gutiérrez](https://github.com/MarcoCerejido) | Entities, models, DTOs and configuration |
| [Victor Cortinas Ruiz](https://github.com/Corti23) | REST controllers, RabbitMQ inter-service communication and Docker Compose |
| [Gonzalo de la Casa Paredes](https://github.com/GonzaloCasaParedes) | Repositories, services and Docker/API verification |
| [Alejandro Olías Núñez](https://github.com/Alejandro-ON) | Message listeners, application configuration, API exceptions and web interface |

### My contributions — Victor Cortinas Ruiz

- Developed the REST controllers for [instances](api/src/main/java/com/cpd/api/controller/InstanceController.java) and [disks](api/src/main/java/com/cpd/api/controller/DiskController.java).
- Worked on asynchronous communication between services using RabbitMQ, including [API messaging configuration](api/src/main/java/com/cpd/api/config/RabbitMQConfig.java) and [disk messaging configuration](disk/src/main/java/com/cpd/disk/config/RabbitMQConfig.java).
- Configured [Docker Compose](docker-compose.yml) to coordinate the application services and infrastructure.

### Detailed contribution record

The original five selected commits and five source-file references per contributor are preserved below. Expand each entry to inspect the evidence.

<details>
<summary><strong>Marco Cerejido — selected commits and source files</strong></summary>

**Selected commits:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/709580395e8509202fff7dc1b8b664dc88ced8c0) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/e134d2e90b844994305a8eb40d138a212f65fa09) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/61e828574edd589c6f89f22f2550e1862f5bc41b) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/57134f7cb348089dad938ad7380551ab74cedc15) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/7933de8aa3447e32006ba1bf1debad0b32139db7)

**Source files:**

- [haproxy.cfg](haproxy.cfg)
- [InstanceResponse.java](api/src/main/java/com/cpd/api/dto/InstanceResponse.java)
- [CreateInstanceRequest.java](api/src/main/java/com/cpd/api/dto/CreateInstanceRequest.java)
- [Instance.java](api/src/main/java/com/cpd/api/model/Instance.java)
- [DiskEntity.java](api/src/main/java/com/cpd/api/entity/DiskEntity.java)

</details>

<details>
<summary><strong>Gonzalo de la Casa Paredes — selected commits and source files</strong></summary>

**Selected commits:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/56bcd776f07aadfa917af697f70978cf8118cc13) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/0d10a7b9e69bce991aeef2829299012f798c96ed) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/d772384f25e337ada46b25bd26a051d1b2a33c46) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/7b83ed2693f10236d1922e5942e3de16e2d81702) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/019fbbd95bf58bb0c3749da852a7b89dce4bdf6f)

**Source files:**

- [api.postman_collection.json](api.postman_collection.json)
- [InstanceService.java](api/src/main/java/com/cpd/api/services/InstanceService.java)
- [DiskService.java](disk/src/main/java/com/cpd/disk/service/DiskService.java)
- [InstanceService.java](instance/src/main/java/com/cpd/instance/service/InstanceService.java)
- [Dockerfile](api/Dockerfile)

</details>

<details>
<summary><strong>Alejandro Olías Núñez — selected commits and source files</strong></summary>

**Selected commits:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/6fd2a755828905869db12de5ec22e7be9af1c3f7) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/a89c035476436f93e1d5780051348a6f9953b17b) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/31e8d82ef9483ec50345ea0cf7b6ae04aa99ba76) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/382ad2c2b9ce2a376c601711e2b6455363956e53) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/8522e25a1415bf2c6f11639f138b119af58420b5)

**Source files:**

- [DiskStatusListener.java](api/src/main/java/com/cpd/api/listener/DiskStatusListener.java)
- [InstanceStatusListener.java](api/src/main/java/com/cpd/api/listener/InstanceStatusListener.java)
- [DiskRequestListener.java](disk/src/main/java/com/cpd/disk/listener/DiskRequestListener.java)
- [InstanceRequestListener.java](instance/src/main/java/com/cpd/instance/listener/InstanceRequestListener.java)
- [GlobalExceptionHandler.java](api/src/main/java/com/cpd/api/exception/GlobalExceptionHandler.java)

</details>

<details>
<summary><strong>Víctor Cortinas Ruiz — selected commits and source files</strong></summary>

**Selected commits:** [1](https://github.com/Corti23/cloud-infrastructure-simulator/commit/1fcfc4582eee0efd6961ea80b85b753990aed9c1) · [2](https://github.com/Corti23/cloud-infrastructure-simulator/commit/3a8810a791e8e5026530af660b280ec52843b949) · [3](https://github.com/Corti23/cloud-infrastructure-simulator/commit/27e1da5a4dd4f388d26d7c7a13cbe3f06452b1e6) · [4](https://github.com/Corti23/cloud-infrastructure-simulator/commit/129644941f03dc9cb43ed73d96f46bdcd9f4284c) · [5](https://github.com/Corti23/cloud-infrastructure-simulator/commit/2e115d45e2fede8a2f7bcb370e07014ac0a1a342)

**Source files:**

- [docker-compose.yml](docker-compose.yml)
- [DiskController.java](api/src/main/java/com/cpd/api/controller/DiskController.java)
- [InstanceController.java](api/src/main/java/com/cpd/api/controller/InstanceController.java)
- [RabbitMQConfig.java](api/src/main/java/com/cpd/api/config/RabbitMQConfig.java)
- [RabbitMQConfig.java](disk/src/main/java/com/cpd/disk/config/RabbitMQConfig.java)

</details>

## Engineering lessons & next steps

This project provides practical experience with service decomposition, asynchronous messaging, resource lifecycle modelling and containerised deployments. Its current scope is educational rather than production-ready.

Potential improvements:

- Build application images directly through Compose and add reliable dependency readiness checks.
- Improve provisioning consistency with transactions, idempotency, durable queues and retry/dead-letter handling; reuse and shut down scheduler resources correctly.
- Align standalone disk creation, deletion rules and frontend response handling with API behaviour.
- Add automated integration tests, CI and structured logging/metrics.
- Externalise development credentials, restrict exposed ports and add authentication and authorisation before any remote deployment.
- Explore separate service-owned data, multiple API replicas and a controlled cloud deployment.

---

<p align="center">Software Engineering · Distributed Systems · Cloud Computing</p>
