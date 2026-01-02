# Docker Installation on AWS (Ubuntu)

This document explains how to install and configure Docker on an AWS Ubuntu server.

---

## Step 1: Update package list
Update system packages before installing Docker.

```bash
sudo apt-get update
```

## Step 2: Install Docker
Install Docker using the official Ubuntu package.

```bash
sudo apt-get install -y docker.io
```

## Step 3: Check Docker service status
Ensure Docker service is running and active.

```bash
sudo systemctl status docker
```

## Step 4: Verify Docker installation
Run Docker command to check installation. If permission denied error appears, follow the next steps.

```bash
docker ps
```

## Step 5: Check current user
Check the currently logged-in user.

```bash
whoami
```

## Step 6: Add current user to Docker group
This allows running Docker commands without sudo.

```bash
sudo usermod -aG docker $USER
```

## Step 7: Apply group changes without logout
Apply Docker group changes immediately.

```bash
newgrp docker
```

## Step 8: Test Docker again
Verify Docker works without sudo.

```bash
docker ps
```

## Step 9: Enable Docker on system boot
Ensure Docker starts automatically after server reboot.

```bash
sudo systemctl enable docker
```