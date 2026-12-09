# Node.js Task Manager – End-to-End CI/CD with Jenkins, Docker & Kubernetes

## Project Overview

This project demonstrates the development, containerization, continuous integration, and continuous deployment of a Node.js Task Manager application using AWS EC2, Jenkins, Docker, and Kubernetes (MicroK8s).

The application is integrated with a Jenkins CI/CD pipeline that automates the following activities:

- Source code checkout from GitHub.
- Installation of Node.js dependencies.
- Automated application testing using Jest.
- Docker image creation.
- Publishing Docker images to Docker Hub with unique build-number tags.
- Secure SSH connectivity between Jenkins and a separate Kubernetes EC2 instance.
- Automated application deployment on a MicroK8s cluster.
- Kubernetes rolling updates and deployment verification.

## Project Objectives

1. Implement an automated CI/CD pipeline using Jenkins.
2. Containerize a Node.js application using Docker.
3. Maintain versioned Docker images in Docker Hub.
4. Deploy applications on Kubernetes using YAML manifests.
5. Automate remote Kubernetes deployment through Jenkins and SSH.
6. Understand Kubernetes deployment updates and rollback mechanisms.

## Application Features

- Node.js-based Task Manager API.
- Create new tasks.
- Retrieve existing tasks.
- Health-check endpoint.
- Input validation.
- Automated unit testing using Jest and Supertest.

 ## System Architecture

The following architecture illustrates the end-to-end CI/CD workflow.

```text
                 Developer
                     |
                     | Push source code
                     v
              GitHub Repository
                     |
                     | Jenkins Pipeline Trigger
                     v
          +--------------------------+
          |     AWS EC2 Instance     |
          |      Jenkins Server     |
          |--------------------------|
          | 1. Git Checkout          |
          | 2. npm ci                |
          | 3. Jest Testing          |
          | 4. Docker Build          |
          | 5. Docker Push           |
          +--------------------------+
                     |
                     | Push versioned image
                     v
               Docker Hub
                     |
                     | Pull application image
                     v
          +--------------------------+
          |     AWS EC2 Instance     |
          |    Kubernetes Server    |
          |       MicroK8s          |
          |--------------------------|
          | Kubernetes Deployment   |
          |       3 Replicas         |
          |                          |
          |   Node.js Application    |
          |       Pods               |
          |                          |
          |   Kubernetes Service    |
          |       NodePort           |
          |       30081              |
          +--------------------------+
                     |
                     v
              End User / Browser
                     |
                     v
         http://<EC2-PUBLIC-IP>:30081
```

### CI/CD Workflow

1. Developer pushes application changes to GitHub.
2. Jenkins retrieves the latest source code.
3. Jenkins installs dependencies using `npm ci`.
4. Jest executes automated test cases.
5. Jenkins builds the Docker image.
6. Jenkins pushes the versioned image to Docker Hub.
7. Jenkins connects securely to the Kubernetes EC2 instance through SSH.
8. Jenkins applies Kubernetes manifests and updates the application image.
9. MicroK8s performs the Kubernetes rolling update.
10. Jenkins verifies deployment completion using rollout status.

### Application Access

The Node.js application is exposed through a Kubernetes NodePort Service.

- Service Type: NodePort
- NodePort: 30081
- Service Port: 80
- Container Port: 5000

Application URL:

`http://<KUBERNETES-EC2-PUBLIC-IP>:30081`

## Technologies Used

| Technology | Purpose |
|---|---|
| **AWS EC2** | Hosting Jenkins and Kubernetes servers |
| **Ubuntu Linux** | Operating system for EC2 instances |
| **Git** | Version control |
| **GitHub** | Source code repository |
| **Jenkins** | Continuous Integration and Continuous Deployment |
| **Node.js** | Backend application development |
| **npm** | Dependency management |
| **Jest** | Automated unit testing |
| **Docker** | Application containerization |
| **Docker Hub** | Docker image repository |
| **Kubernetes (MicroK8s)** | Container orchestration |
| **Kubernetes YAML** | Deployment and Service configuration |
| **SSH** | Secure remote server connectivity |
| **SCP** | Secure transfer of Kubernetes manifest files |
| **Bash/Shell Scripting** | Pipeline automation |

### Key DevOps Concepts Implemented

- Continuous Integration (CI)
- Continuous Deployment (CD)
- Automated Testing
- Docker Image Versioning
- Containerization
- Kubernetes Deployments and Services
- Rolling Updates
- Deployment Verification
- Remote Server Automation

## Project Directory Structure

```text
nodejs-task-manager-cicd/
│
├── kubernetes/
│   ├── deployment.yaml       # Kubernetes Deployment configuration
│   ├── service.yaml          # Kubernetes NodePort Service
│   └── ingress.yaml          # Reserved for future Ingress implementation
│
├── public/
│   ├── index.html            # Frontend HTML
│   ├── script.js             # Frontend JavaScript
│   └── style.css             # Frontend styling
│
├── tests/
│   └── app.test.js           # Automated application test cases
│
├── .dockerignore             # Files excluded from Docker build context
├── .gitignore                # Files excluded from Git
├── app.js                    # Application routes and business logic
├── server.js                 # Node.js application entry point
├── Dockerfile                # Docker image build instructions
├── Jenkinsfile               # Jenkins CI/CD pipeline
├── package.json              # Project metadata and dependencies
├── package-lock.json         # Locked dependency versions
└── README.md                 # Project documentation
```

### Directory and File Description

| File / Directory | Description |
|---|---|
| `app.js` | Contains application logic and API routes |
| `server.js` | Starts the Node.js server |
| `public/` | Contains frontend HTML, CSS and JavaScript |
| `tests/` | Contains Jest automated test cases |
| `Dockerfile` | Defines the application container image |
| `Jenkinsfile` | Automates the CI/CD pipeline |
| `kubernetes/` | Contains Kubernetes deployment manifests |
| `deployment.yaml` | Defines application replicas and container configuration |
| `service.yaml` | Exposes the application using NodePort |
| `.dockerignore` | Prevents unnecessary files from entering Docker build context |
| `.gitignore` | Excludes unnecessary files from Git tracking |
