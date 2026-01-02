* install docker on aws server
`sudo apt-get update
sudo apt-get install docker.io
sudo systemctl status docker
docker ps
whoami
sudo usermod -aG docker $USER
newgrp docker`