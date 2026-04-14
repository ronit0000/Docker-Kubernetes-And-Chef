# Docker Kubernetes And Chef



### Containers vs Virtual Machines (Basics 🔥)

- **Containers & Virtual Machines** help make applications independent from underlying infrastructure.

#### Container

- Software package containing:
  - Application code
  - Libraries
  - Dependencies
- Ensures **portability** → runs same on any system

#### Virtual Machine (VM)

- Digital copy of a physical machine
- Each VM has:
  - Its own operating system
- Multiple VMs can run on a single host OS

👉 Key Idea:

- Containers = lightweight & portable
- VMs = heavy but fully isolated

---



Docker is an open-source platform designed to build, deploy, and manage containerized applications. It allows developers to package an application and its dependencies into a lightweight, portable unit called a container.

### Notes

- **Docker** = Open-source platform
- Used to **build + deploy + manage apps**
- Uses **containers** (lightweight units)
- Container = **app + all dependencies**
- Ensures **same behavior in all environments** (dev → prod)
- Key idea: **"Build once, run anywhere"**

### Docker Tools (Basics)

- **Docker Compose** → Manage multiple containers together
- **Docker Hub** → Store & share container images (cloud repo)
- **Docker Swarm** → Orchestration (less used now, Kubernetes popular)

---

### Docker Architecture (Important 🔥)

- Docker follows **Client-Server Architecture**
- Used to **create, deploy, manage containers efficiently**

#### 1. Docker Engine

- Core component to run & manage containers

**Docker Daemon (dockerd):**

- Background service on host
- Manages:
  - Images
  - Containers
  - Networks
  - Volumes
- Communicates via **REST API**

**Docker Client (docker):**

- CLI tool used by users
- Commands:
  - `docker run`
  - `docker build`
  - `docker ps`
- Sends requests to daemon

**REST API:**

- Interface between client & daemon
- Allows programmatic interaction

#### 2. Docker Objects

- **Images** → Templates for containers
- **Containers** → Running instances
- **Networks** → Communication between containers
- **Volumes** → Persistent data storage

#### 3. Docker Registry

- Stores & distributes images
- Example: Docker Hub
- Commands:
  - `docker pull` → download image
  - `docker push` → upload image

#### 4. Docker Storage

- Used for saving data
- Types:
  - Volumes → Managed by Docker
  - Bind Mounts → Link host directory

---

### Key Docker Components (Exam Focus 🔥)

#### 1. Docker Engine (Core 🔥)

- **Docker Engine** = Heart of Docker
- Responsible for:
  - Building containers
  - Running containers
  - Managing containers

**Docker Daemon (dockerd):**

- Runs in background on host machine
- Manages:
  - Containers
  - Images
  - Networks
  - Volumes
- Handles API requests
- Performs actions:
  - Start / Stop containers

#### 2. Docker CLI

- Command-line tool to interact with Docker
- Examples: `docker run`, `docker build`, `docker ps`

#### 2. Containerd

- Manages container lifecycle (start/stop)
- Bridge between Docker & low-level runtime (runc)

#### 3. Docker Images

- **Template to create containers**
- Contains:
  - App code
  - Dependencies & libraries
  - Config files
- **Immutable & layered** (faster builds, less storage)

#### 4. Docker Containers

- Running instance of an image
- Provides **isolated environment**
- Shares OS kernel → **lightweight (better than VM)**

#### 5. Dockerfile

- Text file to build image
- Important commands:
  - `FROM` → Base image
  - `RUN` → Execute commands
  - `COPY/ADD` → Add files
  - `CMD/ENTRYPOINT` → Run app

#### 6. Docker Hub

- Registry to store/share images
- Example images: nginx, mysql

#### 7. Docker Compose

- Manage multi-container apps
- Uses `docker-compose.yml`

#### 8. Docker Swarm

- Clustering & orchestration tool
- Scale containers across nodes

#### 9. Docker Networking

- **Bridge** → Default (single host)
- **Overlay** → Multi-host communication
- **Custom** → User-defined networks

#### 10. Docker Volumes

- Used for **data persistence**
- Types:
  - Named Volumes → Managed by Docker
  - Bind Mounts → Link host folder

#### 11. Docker Desktop

- GUI tool for managing Docker locally
- Supports Windows & macOS

##

### Docker Architecture (Important 🔥)

- Docker follows **Client-Server Architecture**
- Used to **create, deploy, manage containers efficiently**

#### 1. Key Components of Docker Architecture

**Docker Engine:**

- Core of Docker (builds & runs containers)

**Docker Daemon (dockerd):**

- Background service on host machine
- Manages:
  - Images
  - Containers
  - Networks
  - Volumes
- Communicates via **REST API**

**Docker Client (docker):**

- Command-line tool
- Commands:
  - `docker run`
  - `docker build`
  - `docker ps`
- Sends requests to daemon

**REST API:**

- Interface between client & daemon
- Used for programmatic communication

#### 2. Docker Objects

- **Images** → Immutable templates (app + dependencies)
- **Containers** → Running instances of images
- **Networks** → Enable communication
- **Volumes** → Persistent data storage

#### 3. Docker Registry

- Stores & distributes images
- Example: Docker Hub
- Other: AWS ECR, Azure Registry
- Commands:
  - `docker pull` → Download image
  - `docker push` → Upload image

#### 4. Docker Storage

- Handles data persistence
- Types:
  - Volumes → Managed by Docker
  - Bind Mounts → Map host directory

---

### Docker Architecture Layers

#### 1. Host Layer

- Physical or Virtual Machine where Docker is installed
- Includes:
  - **Operating System** → Uses kernel features (namespaces, cgroups)
  - **Docker Daemon** → Manages Docker processes

#### 2. Container Layer

- Each container = lightweight app instance
- Containers share OS kernel
- But remain **isolated from each other**

#### 3. Image Layer

- Images = building blocks of containers
- Created using **Dockerfile**
- Stored in **layers** (efficient storage & reuse)

---

### Key Processes in Docker Architecture

#### 1. Building an Image

- Defined using **Dockerfile**
- Docker daemon reads instructions
- Creates **layered image** using UnionFS

#### 2. Running Container

- Containers are created from images
- `docker run` → starts container
- Runs in **isolated environment**

#### 3. Networking

- Types:
  - **Bridge** → Default (same host)
  - **Host** → Shares host network
  - **Overlay** → Multi-host communication

#### 4. Data Management

- Provides persistent storage
- Types:
  - **Volumes** → Secure & Docker-managed
  - **Bind Mounts** → Link host directory

---

### Virtualization (Important 🔥)

- **Virtualization** = Creating virtual (software-based) versions of resources
- Resources include:
  - Computers
  - Storage
  - Networks
  - Servers
  - Applications

#### What it does

- Splits one physical machine into **multiple Virtual Machines (VMs)**
- Each VM:
  - Runs independently
  - Can have different OS/apps
  - Shares same hardware resources

#### How Virtualization Works

- A **virtualization layer** is added between:
  - Hardware and Operating System
- Enables multiple virtual servers on one machine
- Leads to:
  - Cost savings
  - Better resource utilization
  - Foundation of **cloud computing**

#### Hypervisor (Core Concept)

- Software that manages virtualization
- Responsibilities:
  - Allocates CPU, Memory, Storage
  - Acts as **middle layer** between VMs & hardware

#### Key Features

- Run **multiple OS on same hardware**
- Each VM has its own **guest OS**
- Guest OS performs:
  - Booting
  - Kernel loading
- Strong isolation:
  - VMs don’t get full access to host OS

---

### What is a Container?

- A **container** is a single software package built using containerization
- It is:
  - Standalone
  - Independent of host OS
- Can run on **multiple platforms without issues**

#### Key Features

- Shares host OS **kernel**
- No need to include full OS → **lightweight**
- **Fast startup time**

---

### Containerization

- **Containerization** = Packaging application with:

  - Code
  - Libraries
  - Config files
  - Dependencies

- Key Idea:

  - **Write once, run anywhere**
  - Makes application **highly portable**

- Example:

  - **Docker**

---

### Application Containerization

- Containers are:

  - Lightweight
  - Portable
  - Self-contained

- Used to run apps consistently across:

  - Development
  - Testing
  - Production

- Deployed using orchestration tools like:

  - Kubernetes

#### Important Point

- Containers use **host OS**
- Unlike VMs → no need to install separate OS

---

### DevOps vs Traditional IT (Important 🔥)

| Feature        | Traditional IT             | DevOps                                     |
| -------------- | -------------------------- | ------------------------------------------ |
| Approach       | Separate teams (Dev & Ops) | Collaboration between Dev & Ops            |
| Process        | Sequential (Waterfall)     | Continuous (CI/CD)                         |
| Speed          | Slow deployment            | Fast & frequent deployment                 |
| Automation     | Mostly manual              | Highly automated                           |
| Testing        | Done after development     | Continuous testing                         |
| Deployment     | Infrequent releases        | Frequent releases                          |
| Communication  | Limited between teams      | Strong collaboration                       |
| Error Handling | Reactive (fix after issue) | Proactive (prevent issues)                 |
| Scalability    | Hard to scale              | Easily scalable                            |
| Tools Used     | Basic tools                | Modern tools (Docker, Jenkins, Kubernetes) |

---

### DevOps Practices and Tools (Important 🔥)

#### 1. Version Control Systems

- Git
- GitHub
- GitLab
- Bitbucket

#### 2. CI/CD Tools

- Jenkins
- GitLab CI
- CircleCI
- Travis CI
- Azure DevOps
- Bamboo

#### 3. Configuration Management

- Ansible
- Puppet
- Chef
- SaltStack

#### 4. Containerization

- Docker
- Kubernetes

#### 5. Cloud Platforms

- AWS
- Microsoft Azure
- Google Cloud Platform

#### 6. Monitoring and Logging

- Prometheus
- Grafana
- Nagios
- ELK Stack
- Splunk

#### 7. Collaboration Tools

- Slack
- Microsoft Teams
- Jira
- Confluence
- Trello

---

### Configuration Management Tools (Important 🔥)

- Tools used to **automate infrastructure & application configuration**
- Helps in:
  - Consistency
  - Reliability
  - Scalability

#### Key Concepts

- **Infrastructure as Code (IaC)** → Treat infra like code
- **Automation** → Reduces manual work & errors
- **Idempotency** → Same result even if applied multiple times
- Integrates with **DevOps & CI/CD pipelines**

#### Popular Tools

- Chef
- Puppet
- Ansible
- SaltStack
- PowerShell DSC

---

### Chef (Configuration Management Tool)

- Open-source tool for:
  - Infrastructure provisioning
  - Configuration
  - Deployment

#### Components

- **Chef Server** → Central system storing configs
- **Chef Workstation** → Where configs are created
- **Node** → Machines managed by Chef

#### Important Tools

- **Knife** → CLI tool to interact with Chef Server

#### Key Concepts

- **Cookbooks** → Collection of configurations
- **Recipes** → Instructions inside cookbooks

#### Working Flow

- Setup Chef Server & Workstation
- Bootstrap nodes with **Chef Client**
- Use **SSH keys** for secure communication
- Upload cookbooks to server
- Apply configs to nodes

---

### Ansible (Important 🔥)

#### What is Ansible?

- A **configuration management tool**
- Used to bring systems to a **desired state**
- Similar tools: Puppet, Chef, Salt, CFEngine

#### Why Choose Ansible?

- Requires only:
  - SSH
  - Python
- ❌ No agents/daemons required (Agentless)
- Uses **SSH → Secure**
- Easy to learn & use
- Lightweight & efficient

#### Key Features

- Python-based open-source tool
- Works on:
  - Linux/Unix
  - Windows
- Introduced in **2012**, acquired by **Red Hat (2015)**
- Low learning curve

---

### Ansible Architecture

#### 1. Ansible Controller

- Main system where Ansible is installed
- Executes playbooks

#### 2. Managed Nodes

- Target machines controlled by Ansible
- No agent needed

---

### Important Concepts in Ansible

#### 1. Playbook

- Written in **YAML**
- Contains set of tasks to execute
- Example: Install package, start service

#### 2. Inventory

- List of target systems (nodes)

#### 3. Modules

- Small programs used to perform tasks
- Example:
  - install package
  - create user

#### 4. Tasks

- Individual actions in playbook

#### 5. Roles

- Organize playbooks into reusable structure

---

### Docker vs Kubernetes (Important 🔥)

#### Docker

- Container runtime (container engine)
- Used to:
  - Build containers
  - Run containers
- Container = App + dependencies

#### Kubernetes

- Platform for **managing containers**
- Handles:
  - Deployment
  - Scaling
  - Management

👉 Key Difference:

- Docker → Creates & runs containers
- Kubernetes → Manages containers at scale

---

### Kubernetes (Overview 🔥)

- Open-source orchestration tool
- Automates:
  - Deployment
  - Scaling
  - Management
- Developed by **Google**
- Managed by **CNCF**
- Written in **Go language**

---

### Kubernetes Components

- Pods
- Labels & Selectors
- Controllers
- Services

---

### Nodes

- Physical or Virtual Machines
- Run pods
- Cluster can scale by adding nodes

#### Kubelet

- Runs on each node
- Communicates with control plane
- Ensures containers are running

---

### Pods (Very Important 🔥)

- Smallest unit in Kubernetes
- Contains one or more containers
- Shares:
  - Network
  - Storage

#### Key Points

- Each pod has unique IP
- Managed by kubelet
- Can run multiple apps
- Uses CPU, RAM, Storage from host

---

### Labels & Selectors

- Labels = key-value pairs
- Used to identify resources
- Selectors → find matching labels

---

### Controllers

- Maintain desired state of pods

#### Types

- Replication Controller → scale pods
- DaemonSet → one pod per node
- Job → batch processing

---

### Services

- Group of pods
- Provides:
  - Unique IP
  - DNS
- Enables:
  - Load balancing
  - High availability

---

### Kubernetes Architecture

- Follows **Master-Node architecture**

#### Master Components

- etcd
- API Server
- Scheduler
- Controller Manager

#### Node Components

- Kubelet
- kube-proxy
- Pods

---

### Node vs Pod

- **Node** → Physical/Virtual machine
- **Pod** → Smallest execution unit (contains containers)

---

### Kubernetes Features

- Self-healing
- Load balancing
- Auto scaling
- High availability
- Monitoring
- Rolling updates & rollback
- Secret & config management

---

### Microservices Architecture (Important 🔥)

- Application built as **small, independent services**
- Each service handles a **specific function**
- Services communicate via **APIs**

#### Key Characteristics

- Decoupled → easy updates
- Flexible → different languages
- Scalable → scale individual services
- Fault Isolation → failure in one doesn’t break whole system

#### Implementation Stack

- Languages: Python, Java, Node.js
- APIs: REST, GraphQL, gRPC
- Service Discovery: Consul, Eureka
- Monitoring: Prometheus, Grafana, ELK
- Containerization: Docker

---

### CI/CD Pipelines with Containers (Important 🔥)

- CI/CD = Automates **build → test → deploy**
- Containers ensure **same environment everywhere**

#### Components

- CI (Continuous Integration) → Code build & test
- CD (Continuous Delivery) → Deployment ready anytime
- Containers → Package app + dependencies
- Orchestration → Manage containers (Kubernetes)

#### Workflow

1. Code Commit (Git)
2. Build (create container image)
3. Test (automated testing)
4. Deploy (staging/production)
5. Monitor (performance & logs)

#### Benefits

- Consistency
- Faster deployment
- Scalability
- Fault tolerance

---

### DevOps Practices with Containers (Important 🔥)

#### 1. Containerization

- Package apps into containers
- Portable & lightweight
- Tool: Docker

#### 2. Infrastructure as Code (IaC)

- Automate infrastructure setup
- Tools: Terraform, Ansible, CloudFormation

#### 3. CI/CD

- Automate build, test, deploy
- Tools: Jenkins, GitHub Actions, GitLab CI

#### 4. Orchestration

- Manage containers at scale
- Tools: Kubernetes, Docker Swarm

#### 5. Monitoring & Logging

- Tools: Prometheus, Grafana, ELK, Datadog

#### 6. DevSecOps (Security)

- Add security in pipeline
- Tools: Trivy, Clair, Falco

#### 7. Scaling & Auto-Healing

- Auto-scale apps
- Restart failed containers

#### 8. Configuration Management

- Manage configs securely
- Tools: ConfigMaps, Secrets, Vault

---

### Minikube (Local Kubernetes Development) 🔥

#### Introduction

- Minikube = Tool to run **single-node Kubernetes cluster locally**
- Used for:
  - Testing
  - Development
  - Learning Kubernetes
- Lightweight & easy to use

---

#### Features

- Easy setup (Windows, macOS, Linux)
- Runs **single-node cluster** (in VM)
- Provides **isolated environment**
- Supports multiple Kubernetes versions

---

#### Benefits

- Local development without remote cluster
- Fast iteration (quick testing & changes)
- Works offline
- Good for learning Kubernetes

---

#### Getting Started

1. Install Minikube
2. Start cluster → `minikube start`
3. Use `kubectl` to interact
4. Deploy & test applications

---

#### Important Commands

- `minikube start` → Start cluster
- `minikube stop` → Stop cluster
- `minikube delete` → Delete cluster
- `minikube dashboard` → Open UI
- `minikube status` → Check status
- `minikube addons` → Manage addons

---

#### Minikube in Kubernetes Ecosystem

- Works with tools like:
  - kubectl
  - Helm
  - Skaffold
- Helps improve development & deployment workflow

---

### Self Assessment Questions & Answers (Exam Prep 🔥)

#### 1. Docker Workflow

**Answer:**

- Write Dockerfile → define app setup
- Build Image → `docker build`
- Store Image → Docker Hub/Registry
- Run Container → `docker run`
- Manage → start, stop, scale containers

---

#### 2. Virtualization & Advantages

**Answer:**

- Virtualization = creating virtual machines using hypervisor

**Advantages:**

- Better resource utilization
- Cost saving
- Run multiple OS
- Isolation & security

**Examples:**

- Cloud computing (AWS, Azure)
- Testing multiple OS

---

#### 3. Benefits of Docker

**Answer:**

- Scalability → easily scale containers
- Resource efficiency → lightweight (no full OS)
- Portability → run anywhere
- Easy updates → rebuild image

---

#### 4. How to Implement Docker MySQL

**Answer:**

```bash
docker run -d -p 3306:3306 --name mysql-container -e MYSQL_ROOT_PASSWORD=root mysql
```

---

#### 5. Delete Images & Containers Permanently

**Answer:**

```bash
docker rm -f <container_id>
docker rmi -f <image_id>
```

---

#### 6. Docker Builds & Automated Builds

**Answer:**

- Docker Build → create image from Dockerfile
- Automated Build → auto build from Git repo (Docker Hub)

---

#### 7. Dockerfile Attributes

**Answer:**

- FROM → base image
- RUN → execute commands
- COPY/ADD → add files
- CMD → default command
- ENTRYPOINT → main command

---

#### 8. Docker Build Command

**Answer:**

```bash
docker build -t image_name .
```

---

#### 9. Docker Compose

**Answer:**

- Tool to manage multi-container apps
- Uses `docker-compose.yml`
- Run using:

```bash
docker-compose up
```

---

#### 10. Docker Networking

**Answer:**

- Bridge → default network
- Host → shares host network
- Overlay → multi-host communication

---

