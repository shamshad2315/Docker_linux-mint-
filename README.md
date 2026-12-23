# Docker_linux-mint-
A beginner-friendly guide to Docker on Linux Mint. Covers installation, images, containers, volumes, Docker Compose, and the essential commands you'll use every day.


\\\
# Docker on Linux Mint 🐳

A beginner-friendly guide to installing and using Docker on Linux Mint.

## Contents
- [What is Docker?](#what-is-docker)
- [Key concepts](#key-concepts)
- [Installation](#installation)
- [Essential commands](#essential-commands)
- [Writing a Dockerfile](#writing-a-dockerfile)
- [Docker Compose](#docker-compose)
- [Volumes](#volumes)
- [Troubleshooting](#troubleshooting)

## What is Docker?

Docker is an open-source platform that packages an application with its dependencies into a **container**, so it runs consistently across machines. Containers share the host's Linux kernel, which makes them lighter and faster than virtual machines.

## Key concepts

| Term | Meaning |
|---|---|
| Image | A read-only template used to create containers |
| Container | A running (or stopped) instance of an image |
| Dockerfile | Instructions for building an image |
| Volume | Storage that survives container removal |
| Docker Compose | Runs multiple containers from one YAML file |
| Docker Hub | An online registry of images |

## Installation

These steps are for the Ubuntu-based editions of Linux Mint, not LMDE. Docker does not officially support derivative distributions such as Mint, although its Ubuntu repository generally works.

```bash
# 1. Install prerequisites
sudo apt update
sudo apt install ca-certificates curl

# 2. Add Docker's GPG key
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 3. Add the repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$UBUNTU_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Install Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 5. Verify
sudo docker run hello-world
```

### Run Docker without sudo (optional)

```bash
sudo usermod -aG docker $USER
```

Log out and back in afterwards. **Warning:** members of the `docker` group have root-level access to the system.

## Essential commands

| Command | Purpose |
|---|---|
| `docker pull nginx` | Download an image |
| `docker images` | List images |
| `docker run -d --name web -p 8080:80 nginx` | Run a container in the background |
| `docker ps -a` | List all containers |
| `docker logs web` | View logs |
| `docker exec -it web bash` | Open a shell inside a container |
| `docker stop web` | Stop a container |
| `docker rm web` | Remove a stopped container |
| `docker rmi nginx` | Remove an image |
| `docker system prune` | Delete stopped containers and other unused data |

## Writing a Dockerfile

Create a file named `app.py`:

```python
print("Hello from Docker!")
```

Then a file named `Dockerfile` in the same folder:

```dockerfile
FROM python:3-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
```

Build and run it:

```bash
docker build -t my-app .
docker run --rm my-app
```

## Docker Compose

Create `compose.yaml`:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

```bash
docker compose up -d     # start
docker compose ps        # status
docker compose down      # stop and remove
```

Open http://localhost:8080 to see the Nginx welcome page.

## Volumes

```bash
docker volume create mydata
docker run -d --name db -e POSTGRES_PASSWORD=change-me -v mydata:/var/lib/postgresql postgres:18
docker volume ls
```

## Troubleshooting

- **Permission denied on the Docker socket:** use `sudo`, or add yourself to the `docker` group and log in again.
- **Docker is not running:** `sudo systemctl enable --now docker`
- **Port already in use:** choose another host port, for example `-p 8081:80`.
