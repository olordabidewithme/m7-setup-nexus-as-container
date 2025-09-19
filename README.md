
Demo Project: Deploy Nexus as Docker container 
Technologies used: Docker, Nexus, DigitalOcean, Linux Project Description:
	•	Create and configure Droplet
	•	Set up and run Nexus as a Docker container

1. Create a DigitalOcean Droplet
	- Log in to your DigitalOcean control panel.
	- Click "Create" -> "Droplets".
	- Choose an Ubuntu image (e.g., Ubuntu 25.04 LTS).
	- Select a plan (Basic Shared CPU is sufficient for a demo).
	- Choose a datacenter region.
	- Select SSH Keys and add your public key.     	
		- "cat ~/.ssh/id_rsa.pub"
    		- Paste the public key
	- Name the droplet as "docker-nexus"
	- Create a new firewall and configure inbound rule to allow access to 
    		- port 22  , ssh port from my computer only
    		- port 8081, default HTTP port for nexus serving web requests    		- port 8083
		- port 7071
	- Apply the newly created firewall to created droplet.
	- Finalize and create the Droplet. Note its public IP address.

2. Initial Server Setup & Security Hardening
	- Connect as the root user (initially the only user).
    		- ssh root@178.128.222.37
	- Update System packages
    		- apt update
	- Install docker
		- snap install docker
	- Go to docker hub
		- https://hub.docker.com/r/sonatype/nexus
	- Create volume
		- docker volume create --name nexus-data
	- Run container
		- docker run -d -p 8081:8081 --name nexus -v nexus-data:/sonatype-work sonatype/nexus3
	- Install network tools
		- apt install net-tools
	- Check active ports [8081]
		- netstat -lnpt
	- Make sure root user if not used
		- docker exec -it 22163cb3fd6f /bin/bash
		- whoami
	- Check volume information
		- docker volume ls
		- docker inspect nexus-data
			-"Mountpoint": "/var/snap/docker/common/var-lib-docker/volumes/nexus-data/_data"
