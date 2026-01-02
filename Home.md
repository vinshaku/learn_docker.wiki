# -------------------------------
# Docker Installation on AWS (Ubuntu)
# -------------------------------

# 1. Update package list
sudo apt-get update

# 2. Install Docker
sudo apt-get install -y docker.io

# 3. Check Docker service status
# Ensure Docker is running (active)
sudo systemctl status docker

# 4. Verify Docker installation
# If permission denied error aaye, neeche ke steps follow karo
docker ps

# 5. Check current user
whoami

# 6. Add current user to docker group
# Isse docker commands sudo ke bina chal sakte hain
sudo usermod -aG docker $USER

# 7. Apply group changes without logout
newgrp docker

# 8. Test Docker again
docker ps

# 9. (Optional) Enable Docker to start on boot
# Server reboot ke baad Docker automatically start ho jayega
sudo systemctl enable docker
