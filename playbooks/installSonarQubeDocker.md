# Instructions for Running installSonarQubeDocker.yml

This document provides comprehensive instructions for running the `installSonarQubeDocker.yml` playbook to install and configure SonarQube Code Quality Platform using Docker.

## Overview

The `installSonarQubeDocker.yml` playbook:
1. Installs Docker and Docker Compose
2. Creates SonarQube and PostgreSQL containers
3. Creates configuration files and directories with proper permissions
4. Configures systemd service for automatic startup
5. Sets up kernel parameters for Elasticsearch
6. Configures firewall rules and health checks

## Prerequisites

### 1. Server Requirements
- Ubuntu/Debian-based Linux server
- At least 4GB RAM (8GB recommended)
- At least 20GB free disk space
- Accessible from Ansible Server

### 2. Required Variables
The playbook uses sensible defaults, but you can override them:

#### Environment Variables (Optional)
```bash
# PostgreSQL Database Password (auto-generated if not set)
export POSTGRES_PASSWORD="your_postgres_password_here"
```

## Step-by-Step Instructions

### Step 1: Update Inventory File

Add your target server to the inventory. Edit `inventory/inventory.ini` and add:

```ini
[sonarqube_servers]
YOUR_SERVER_IP
```

Replace:
- `YOUR_SERVER_IP` with your server's IP address

### Step 2: Verify Playbook Structure

Ensure your directory structure looks like this:
```
.
├── inventory/
│   ├── inventory.ini
│   └── group_vars/
│       └── sonarqube_servers.yml
├── playbooks/
│   ├── installSonarQubeDocker.yml
│   └── installSonarQubeDocker.md
└── roles/
    └── sonarqube-docker/
        ├── tasks/
        │   └── main.yml
        ├── defaults/
        │   └── main.yml
        ├── templates/
        │   ├── docker-compose.yml.j2
        │   └── sonarqube-docker.service.j2
        └── handlers/
            └── main.yml
```

### Step 3: Prepare Environment Variables (on Ansible Server)

Set the required environment variables on your Ansible control server:

```bash
# Optional: Customize SonarQube settings
export POSTGRES_PASSWORD="your_postgres_password_here"
```

_Note: A group variables file for the `sonarqube_servers` with above vars already exist under `inventory/group_vars/sonarqube_servers.yml`_

### Step 4: Run the Playbook 

HINT: Use root to get the latest pull under `root@ansible01:/home/infraadmin/observability#` and later switch to `infraadmin` role to run the playbook

#### Basic Execution
```bash
# Standard installation (idempotent - won't restart if already running)
ansible-playbook -i inventory/inventory.ini playbooks/installSonarQubeDocker.yml --limit=sonarqube_servers

# Force restart containers (useful for updates or troubleshooting)
ansible-playbook -i inventory/inventory.ini playbooks/installSonarQubeDocker.yml --limit=sonarqube_servers -e "restart_containers=true"

# Disable anonymous access (require login for all users)
ansible-playbook -i inventory/inventory.ini playbooks/installSonarQubeDocker.yml --limit=sonarqube_servers -e "restart_containers=true" -e "sonarqube_allow_anonymous_access=false"

#### Dry Run (check what would happen)
# Check what the playbook would do without making changes
ansible-playbook -i inventory/inventory.ini playbooks/installSonarQubeDocker.yml --limit=sonarqube_servers --check

# Finally run with verbose output
ansible-playbook -i inventory/inventory.ini playbooks/installSonarQubeDocker.yml -vvv --limit=sonarqube_servers
```

## What the Playbook Does

### 1. Prerequisites Installation
- Installs Docker CE and Docker Compose
- Configures Docker service and enables it
- Sets up Docker GPG keys and repositories

### 2. Directory and Permission Setup
- Creates SonarQube directories with proper permissions
- Sets up PostgreSQL data directory with correct ownership
- Ensures postgres user exists on host system

### 3. Docker Configuration
- Generates docker-compose.yml with SonarQube and PostgreSQL
- Creates Docker network for container communication
- Sets up proper volume mounts and environment variables

### 4. System Configuration
- Configures kernel parameters for Elasticsearch (vm.max_map_count)
- Sets up firewall rules for port 9000
- Creates systemd service for container management

### 5. Container Management
- Intelligently manages containers (only restarts if needed)
- Handles PostgreSQL data directory permissions
- Ensures idempotent operation

### 6. Health Verification
- Waits for SonarQube to be ready
- Displays installation summary with access information

## Verification

After running the playbook, verify the setup:

```bash
# Check service status
ansible sonarqube_servers -i inventory/inventory.ini -a "systemctl status sonarqube-docker"

# Check if SonarQube is responding
ansible sonarqube_servers -i inventory/inventory.ini -a "curl -s http://localhost:9000/api/system/status"

# Check Docker containers
ansible sonarqube_servers -i inventory/inventory.ini -a "docker ps"

# Check Docker Compose status
ansible sonarqube_servers -i inventory/inventory.ini -a "docker-compose -f /opt/sonarqube-docker/docker-compose.yml ps"

# Check container logs
ansible sonarqube_servers -i inventory/inventory.ini -a "docker-compose -f /opt/sonarqube-docker/docker-compose.yml logs"

# Check directory permissions
ansible sonarqube_servers -i inventory/inventory.ini -a "ls -la /opt/sonarqube-docker/"

# Check kernel parameters
ansible sonarqube_servers -i inventory/inventory.ini -a "sysctl vm.max_map_count"
```

## Access Information

After successful installation, SonarQube will be available at:

- **Web Interface**: `http://YOUR_SERVER_IP:9000`
- **Default Admin**: `admin/admin`
- **Database**: PostgreSQL container on internal network
- **Log Files**: `/opt/sonarqube-docker/logs/`
- **Data Directory**: `/opt/sonarqube-docker/data/`

## Configuration Details

### Container Configuration
- **SonarQube Version**: 25.8.0.112029-community
- **PostgreSQL Version**: 15-alpine
- **Network**: sonarqube-network (Docker bridge)

### Authentication Configuration
- **Anonymous Access**: Enabled by default (like SonarQube 10.x)
- **Admin Credentials**: admin/admin
- **Force Authentication**: Disabled via environment variable `SONAR_FORCE_AUTHENTICATION=false`

### Web Server Configuration
- **Host**: `0.0.0.0`
- **Port**: `9000`
- **Context Path**: `/`

### Memory Configuration (Default)
- **Elasticsearch**: 1GB heap
- **Compute Engine**: 2GB heap
- **Web Server**: 2GB heap

### Volume Mounts
- **SonarQube Data**: `/opt/sonarqube-docker/data`
- **SonarQube Logs**: `/opt/sonarqube-docker/logs`
- **SonarQube Extensions**: `/opt/sonarqube-docker/extensions`
- **PostgreSQL Data**: `/opt/sonarqube-docker/postgres-data`

## Troubleshooting

### Common Issues

1. **Service won't start**: Check logs with `sudo journalctl -u sonarqube-docker`
2. **Permission denied**: Check directory ownership and permissions
3. **Container conflicts**: Playbook handles this automatically
4. **Port already in use**: Check if port 9000 is available
5. **Memory issues**: Adjust Java heap size in docker-compose.yml

### Debug Commands

```bash
# Check SonarQube logs
ansible sonarqube_servers -i inventory.ini -a "journalctl -u sonarqube-docker -f"

# Check Docker Compose logs
ansible sonarqube_servers -i inventory.ini -a "docker-compose -f /opt/sonarqube-docker/docker-compose.yml logs -f"

# Test Docker installation
ansible sonarqube_servers -i inventory.ini -a "docker --version"

# Check Docker Compose installation
ansible sonarqube_servers -i inventory.ini -a "docker-compose --version"

# Check if ports are in use
ansible sonarqube_servers -i inventory.ini -a "netstat -tlnp | grep :9000"

# Check disk space
ansible sonarqube_servers -i inventory.ini -a "df -h /opt/sonarqube-docker"

# Check all SonarQube directories
ansible sonarqube_servers -i inventory.ini -a "ls -la /opt/sonarqube-docker/"

# Check container resource usage
ansible sonarqube_servers -i inventory.ini -a "docker stats --no-stream"
```

## Security Notes

⚠️ **IMPORTANT**: Secure your SonarQube installation!

- Change default admin password after first login
- Set `sonarqube_force_auth: true` in production
- Use environment variables for sensitive data
- Ensure proper firewall rules for port 9000
- Consider using SSL/TLS for production deployments
- Regularly update Docker images for security patches

## Integration with CI/CD

After installation, you can integrate SonarQube with your CI/CD pipeline:

1. **Generate Access Token**: Go to User > My Account > Security
2. **Configure SonarQube Scanner**: Add to your build pipeline
3. **Set Quality Gates**: Configure quality thresholds
4. **Set up Webhooks**: For automated notifications

## Example Complete Workflow

```bash
# 1. Set environment variables
export POSTGRES_PASSWORD="mypassword123"

# 2. Navigate to project directory
cd /path/to/observability

# 3. Run the playbook
ansible-playbook -i inventory/inventory.ini playbooks/installSonarQubeDocker.yml --limit=sonarqube_servers

# 4. Verify the setup
ansible sonarqube_servers -i inventory/inventory.ini -a "systemctl status sonarqube-docker"
```

## Next Steps

After installation, you may want to:

1. **Change default admin password** [DONE]
2. **Set up quality gates** and rules [DONE]
3. **Integrate with CI/CD pipelines** [In-Progress]
4. **Configure backup strategies** for your data [TO:DO]
5. **Set up monitoring** and alerting [TO:DO]
6.**Configure SSL/TLS** for secure access [TO:DO]
7. **Update Docker images** regularly for security patches [TO:DO]
