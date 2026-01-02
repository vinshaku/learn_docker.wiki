## Docker Installation on AWS (Ubuntu)

### 1. Update package list
```bash
sudo apt-get update
2. Install Docker
bash
Copy code
sudo apt-get install -y docker.io
3. Check Docker service status
bash
Copy code
sudo systemctl status docker
Ensure Docker is running (active)

4. Verify Docker installation
bash
Copy code
docker ps
If permission denied aaye, to neeche wale steps follow karo

5. Check current user
bash
Copy code
whoami
6. Add current user to docker group
bash
Copy code
sudo usermod -aG docker $USER
Isse docker commands sudo ke bina chal sakte hain

7. Apply group changes without logout
bash
Copy code
newgrp docker
8. Test again
bash
Copy code
docker ps
bash
Copy code

### Extra tip (optional)
Agar server reboot ke baad Docker auto-start chahiye:
```bash
sudo systemctl enable docker