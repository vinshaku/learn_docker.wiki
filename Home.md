# Docker Comprehensive Guide

This guide covers Docker Architecture, Installation on AWS Ubuntu, and fundamental concepts of Images and Containers.

---

## 1. Docker Architecture
Docker uses a client-server architecture. The Docker **client** talks to the Docker **daemon**, which does the heavy lifting of building, running, and distributing your Docker containers.

* **Docker Daemon (dockerd):** Listens for Docker API requests and manages Docker objects such as images, containers, networks, and volumes.
* **Docker Client:** The primary way many Docker users interact with Docker (via the `docker` command).
* **Docker Registry:** Stores Docker images. Docker Hub is a public registry that anyone can use.

---

## 2. Docker Installation (AWS Ubuntu)

Follow these steps to install and configure Docker on an AWS EC2 Ubuntu instance.

### Step 1: Update package list
Update your local package index to ensure you have the latest metadata.
```bash
sudo apt-get update
```

### Step 2: Install Docker
Install the Docker engine using the official Ubuntu repository.
```bash
sudo apt-get install -y docker.io
```

### Step 3: Check Docker service status
Verify that the Docker service is active and running.
```bash
sudo systemctl status docker
```

### Step 4: Verify Docker installation
Run a test command. If you see a "permission denied" error, continue with the user configuration steps below.
```bash
docker ps
```

### Step 5: Check current user
Identify the currently logged-in user.
```bash
whoami
```

### Step 6: Add current user to Docker group
Allow the current user to run Docker commands without needing `sudo`.
```bash
sudo usermod -aG docker $USER
```

### Step 7: Apply group changes without logout
Apply the new group membership immediately without restarting the SSH session.
```bash
newgrp docker
```

### Step 8: Test Docker again
Verify that Docker commands now work without the `sudo` prefix.
```bash
docker ps
```

### Step 9: Enable Docker on system boot
Ensure Docker starts automatically whenever the server is rebooted.
```bash
sudo systemctl enable docker
```

---

## 3. Docker Images
A Docker image is a read-only template that contains a set of instructions for creating a container. It includes the application code, libraries, and dependencies.

* **List local images:** `docker images`
* **Download an image:** `docker pull <image_name>`
* **Remove an image:** `docker rmi <image_id>`

---

## 4. Docker Containers
A container is a runnable instance of an image. You can create, start, stop, move, or delete a container using the Docker API or CLI.

* **Run a container:** `docker run -d --name my-container <image_name>`
* **List running containers:** `docker ps`
* **List all containers (including stopped):** `docker ps -a`
* **Stop a container:** `docker stop <container_id>`
* **Remove a container:** `docker rm <container_id>`

---
> **Tip:** After finishing the installation, if you still face permission issues, log out of your SSH session and log back in to fully refresh user permissions.