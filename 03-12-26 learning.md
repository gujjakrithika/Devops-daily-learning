Today's Learning:

**Date:** 03-Dec-2026

## Topics Covered

### 1. Systemd Service Management
Learned how to manage Docker services using `systemctl`, including editing service configurations, restarting services, checking service status, and reverting custom configurations.

### 2. Docker Service Configuration
Explored how Docker daemon startup settings can be modified to listen on different communication endpoints such as TCP ports instead of the default Unix socket.

### 3. Service Logs and Troubleshooting
Used Docker service logs to monitor daemon activity, investigate startup issues, and understand security warnings through `journalctl` and service status outputs.

### 4. Docker Daemon (dockerd)
Learned that the Docker daemon (`dockerd`) is the background service responsible for managing containers, images, networks, and volumes, while Docker CLI communicates with it through the Docker API.

### 5. Process Management
Practiced identifying and managing running processes, including checking whether Docker daemon processes are active and terminating processes when required.

### 6. File Redirection
Reviewed Linux standard input/output streams and learned how to redirect command output and error messages to files for logging and troubleshooting purposes.


## Commands Practiced

### Service Management

```bash
sudo systemctl edit docker
sudo systemctl restart docker
sudo systemctl status docker
sudo systemctl stop docker.service docker.socket
sudo systemctl revert docker
```

### Log Analysis

```bash
sudo journalctl -u docker
```

### Docker Daemon Operations

```bash
dockerd --help
dockerd --help | grep -i tls
sudo dockerd -H tcp://0.0.0.0:2376
```

### Process Management

```bash
pgrep dockerd
sudo pkill -9 dockerd
```

### API Testing

```bash
curl localhost:2375
curl localhost:2375/version
curl localhost:2375/images/json
```

### File Redirection

```bash
command > output.txt
command >> output.txt
command 2> error.txt
command > output.txt 2>&1
command > /dev/null 2>&1
```

---

## Key Takeaways

- Docker CLI communicates with the Docker daemon through the Docker API.
- Docker uses a Unix socket (`/var/run/docker.sock`) by default for local communication.
- Docker can be configured to listen on TCP ports for remote API access.
- Exposing the Docker API without security can provide root-level access to the host.
- Systemd is responsible for managing Docker services on Linux systems.
- Service logs are essential for troubleshooting startup and configuration issues.
- Process management commands help verify and control running services.
- Input, output, and error streams can be redirected to files for logging and debugging.
