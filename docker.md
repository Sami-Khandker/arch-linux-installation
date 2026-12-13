---
title: Installing Uptime Kuma Using Docker
---

# Installing Uptime Kuma Using Docker

Sami Khandker - CYB 3353 System Administration

## Introduction

For this assignment I installed Docker and Docker Compose on my Ubuntu Server VM hosted in Proxmox. The application I chose to install was Uptime Kuma, an open-source monitoring application that allows users to monitor websites and services. This documentation covers the installation, configuration, and testing of the application.

## Installing Docker and Docker Compose

I started my Ubuntu Server VM in Proxmox and connected to it through SSH using Windows PowerShell.

```bash
ssh username@server-ip
```

Replace username and server-ip with your own VM username and IP address.

Before installing Docker, I updated the package list using the following command.

```bash
sudo apt update
```

I then installed Docker and Docker Compose.

```bash
sudo apt install -y docker.io docker-compose-v2
```

Once the installation was complete, I used the following commands to verify that both were installed successfully and that Docker was running.

```bash
docker --version
docker compose version
sudo systemctl is-active docker
```

![Docker installation](ss1.png)

## Creating the Docker Compose File

I created a directory for Uptime Kuma and navigated into it.

```bash
mkdir uptime-kuma
cd uptime-kuma
```

I then created a docker-compose.yml file using nano.

```bash
nano docker-compose.yml
```

The following is the configuration I used.

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "127.0.0.1:3001:3001"
    volumes:
      - uptime-kuma-data:/app/data

volumes:
  uptime-kuma-data:
```

This file uses the existing Uptime Kuma Docker image, configures port 3001, and creates a volume to store the application data. The port is restricted to localhost so the application is not directly exposed to the network.

I saved the file using Ctrl+O, pressed Enter, and exited nano using Ctrl+X. I then checked the contents of the file.

```bash
cat docker-compose.yml
```

![Docker Compose configuration](ss2.png)

## Starting Uptime Kuma

To download the image and start the container, I ran the following command.

```bash
sudo docker compose up -d
```

I initially encountered an error while Docker was extracting one of the image layers. Running the same command again resolved the issue and the container started successfully.

I then checked the status of the container.

```bash
sudo docker compose ps
```

The output showed that the container was running and healthy.

![Running Docker container](ss3.png)

## Accessing and Configuring Uptime Kuma

I opened another PowerShell window on Windows and connected to my VM using SSH port forwarding.

```bash
ssh -L 3001:127.0.0.1:3001 username@server-ip
```

While keeping the SSH connection open, I entered the following address into my web browser.

```
http://localhost:3001
```

This brought me to the Uptime Kuma setup page. I selected SQLite as the database and created an administrator account.

## Testing Uptime Kuma

To test the application, I clicked Add New Monitor and used the following settings.

- Monitor Type: HTTP(s)
- Friendly Name: Google
- URL: https://www.google.com
- Heartbeat Interval: 60 seconds

I left the remaining settings at their default values and saved the monitor.

After correcting an initial typo in the URL, Uptime Kuma successfully connected to Google and displayed an Up status along with response times and uptime statistics.

![Working Uptime Kuma monitor](ss4.png)

## Conclusion

I successfully installed Docker and Docker Compose on my Proxmox Ubuntu Server VM and used them to set up Uptime Kuma. I verified that the container was running and tested the application by monitoring Google. The application successfully displayed the website's status and response time.

This setup was created for a lab environment and would require additional security measures before being used in production.

## Files and Resources

- [docker-compose.yml](docker-compose.yml)
- [Uptime Kuma GitHub Repository](https://github.com/louislam/uptime-kuma)
- [Arch Linux Installation Documentation](./)
