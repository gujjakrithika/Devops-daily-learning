Today's Learning:

**Date:** 30-11-2026

## Topics Covered
- Docker Engine Architecture
- Docker Service Management with Systemd
- Docker Permissions and Access Control
- Remote Docker Management using SSH and Docker Contexts

## Summary

Today I learned how Docker Engine is installed and managed on a Linux system. I explored Docker's client-server architecture and understood the responsibilities of the Docker client (`docker`) and Docker daemon (`dockerd`). I also learned how both components communicate through the Docker socket, which acts as the interface between users and the Docker Engine.

I gained practical experience managing Docker as a Linux service using `systemd`. This included understanding service status, startup behavior, service configuration files, and how Docker can be configured to start automatically when the system boots.

Another important area was Docker access control. I learned how Linux users, groups, and permissions are used to control access to Docker. By adding users to the `docker` group, Docker commands can be executed without using `sudo`, helping me better understand permission management in Linux environments.

I also explored remote Docker administration using SSH. Instead of logging into a server and running Docker commands manually, I learned how Docker can communicate with a remote Docker daemon over SSH. I worked with Docker Contexts to save connection details and easily switch between local and remote Docker environments.

## Commands Practiced

- `docker`
- `dockerd`
- `systemctl`
- `ssh`
- `docker context`
- `usermod`
- `groups`
- `pgrep`

## Key Takeaways

- Docker follows a client-server architecture where the Docker client communicates with the Docker daemon.
- Docker services are managed through `systemd`, allowing administrators to start, stop, enable, and monitor Docker.
- Linux users, groups, and socket permissions determine who can access Docker.
- SSH provides a secure method for remotely administering Docker hosts.
- Docker Contexts simplify the process of managing multiple Docker environments from a single machine.
- Understanding Docker services, permissions, and remote connectivity is a fundamental skill for Docker and DevOps administration.
