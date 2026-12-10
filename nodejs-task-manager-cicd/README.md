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
6. Understand Kubernetes deployment updates mechanisms.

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
│   ├── deployment.yaml          # Kubernetes Deployment configuration
│   ├── service.yaml             # Kubernetes NodePort Service
│   └── ingress.yaml             # Reserved for future Ingress implementation
│
├── public/
│   ├── index.html               # Frontend HTML
│   ├── script.js                # Frontend JavaScript
│   └── style.css                # Frontend styling
│
├── tests/
│   └── app.test.js              # Automated application test cases
│
├── screenshots/
│   ├── Application UI.png
│   ├── jenkins-pipeline.png
│   ├── jenkins-console-output.png
│   ├── dockerhub-images.png
│   └── kubernetes-deployment.png
│
├── .dockerignore                # Files excluded from Docker build context
├── .gitignore                   # Files excluded from Git
├── app.js                       # Application routes and business logic
├── server.js                    # Node.js application entry point
├── Dockerfile                   # Docker image build instructions
├── Jenkinsfile                  # Jenkins CI/CD pipeline
├── package.json                 # Project metadata and dependencies
├── package-lock.json            # Locked dependency versions
└── README.md                    # Project documentation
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


## Docker Implementation and Kubernetes Deployment

### Architecture Overview

This project uses Docker to containerize the Node.js Task Manager application and Kubernetes (MicroK8s) to manage application deployment.

Jenkins automates the complete CI/CD process, from source code checkout to Kubernetes deployment.

### Technologies Used

- **Source Code Management:** Git and GitHub
- **CI/CD Automation:** Jenkins
- **Application:** Node.js
- **Testing:** Jest
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Container Orchestration:** Kubernetes (MicroK8s)
- **Infrastructure:** AWS EC2
- **Remote Connectivity:** SSH

### CI/CD Workflow

1. Developers push application changes to GitHub.
2. Jenkins retrieves the latest source code.
3. Jenkins installs Node.js dependencies.
4. Jest executes automated application tests.
5. Docker builds an application image.
6. Jenkins tags the image using the Jenkins build number.
7. The Docker image is pushed to Docker Hub.
8. Jenkins establishes an SSH connection to the Kubernetes EC2 instance.
9. Jenkins replaces `IMAGE_PLACEHOLDER` in the Kubernetes deployment manifest with the newly generated Docker image.
10. Kubernetes applies the deployment and service manifests.
11. Kubernetes updates the running application using the new image.
12. Jenkins verifies the deployment using the rollout status command.

### Docker Implementation

The application is packaged into a Docker image using a Dockerfile.

Docker Hub repository:

`vasanthakumara79/nodejs-task-manager`

Images are versioned using Jenkins build numbers to maintain traceability between CI/CD builds and application deployments.

### Kubernetes Implementation

The application is deployed on a separate AWS EC2 instance running MicroK8s.

Kubernetes resources:

- **Deployment:** Manages application replicas and rolling updates.
- **Pods:** Run the Node.js application containers.
- **Service:** Provides network access to the application.
- **Deployment Manifest:** Defines application image, replicas and container configuration.
- **Service Manifest:** Defines application access and port configuration.

### Dynamic Image Deployment

Jenkins dynamically updates the Docker image in the Kubernetes deployment manifest by replacing `IMAGE_PLACEHOLDER` with the generated image tag.

This avoids manually modifying Kubernetes manifests for every application release.

### Deployment Verification

The Kubernetes deployment is verified using:

```bash
sudo microk8s kubectl get deployments
sudo microk8s kubectl get pods
sudo microk8s kubectl get services
sudo microk8s kubectl rollout status deployment/nodejs-deploy
```

### Key Learning Outcomes

- Implemented Jenkins-based CI/CD automation.
- Integrated GitHub with Jenkins.
- Automated Docker image creation and Docker Hub publishing.
- Configured secure SSH connectivity between separate EC2 instances.
- Automated Kubernetes deployment using Jenkins.
- Implemented dynamic Docker image versioning.
- Practiced Kubernetes rolling updates and deployment verification.
  

## Project Screenshots

### 1. Application Running on Kubernetes

The Node.js Task Manager application is successfully deployed on the Kubernetes cluster and accessible through the NodePort service.


<img width="1324" height="715" alt="Application UI" src="https://github.com/user-attachments/assets/b9534b6f-41eb-4d14-b5f0-0e5b1ade0ed1" />


### 2. Jenkins CI/CD Pipeline

The Jenkins declarative pipeline executes the complete CI/CD workflow, including source code checkout, dependency installation, testing, Docker image creation, Docker Hub push, and Kubernetes deploymen

<img width="1341" height="616" alt="jenkins-pipeline" src="https://github.com/user-attachments/assets/64668b40-966e-46a1-b077-bde9d37af8ae" />


### 3. Jenkins Build Console Output

The Jenkins console output confirms successful execution of the deployment pipeline.


<img width="1046" height="577" alt="jenkins-console-output" src="https://github.com/user-attachments/assets/6437c791-7f31-4974-b5ba-4f71d46651d9" />




### 4. Docker Hub Repository

The Docker images are successfully pushed to Docker Hub with version-based tags.


<img width="1354" height="612" alt="dockerhub-images" src="https://github.com/user-attachments/assets/28d7a911-f26b-4103-88bd-f13781cb6057" />




### 5. Kubernetes Deployment Verification

The following commands are executed on the Kubernetes EC2 instance to verify the cluster status and application deployment.


<img width="792" height="280" alt="kubernetes-deployment" src="https://github.com/user-attachments/assets/2ff8b2e2-3469-4c3b-9563-a69afbba5df6" />


The following commands are executed on the Kubernetes EC2 instance to verify the cluster status and application deployment.

Verify Application Deployment:

sudo microk8s kubectl get deployments

Verify Running Pods:

sudo microk8s kubectl get pods 

Verify Kubernetes Services:

sudo microk8s kubectl get services

These commands help verify that the Kubernetes node is Ready, the application deployment is available, the pods are running, and the NodePort service is configured correctly

