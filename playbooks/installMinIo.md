# Instructions for Running installMinIo.yml

This document provides comprehensive instructions for running the `installMinIo.yml` playbook to install and configure MinIO Object Storage server.

## Overview

The `installMinIo.yml` playbook:
1. Creates a dedicated MinIO system user
2. Downloads and installs the MinIO binary
3. Creates data directories with proper permissions
4. Configures systemd service for automatic startup
5. Sets up health monitoring and verification

## Prerequisites

### 1. Server Requirements
- Ubuntu/Debian-based Linux server
- Accessible from Ansible Server

### 2. Required Variables
The playbook uses sensible defaults, but you can override them:

#### Environment Variables (Optional)
```bash
# MinIO Access Credentials (CHANGE THESE IN PRODUCTION!)
export MINIO_SECRET_KEY="your_secret_key_here"
```

## Step-by-Step Instructions

### Step 1: Update Inventory File

Add your target server to the inventory. Edit `inventory/inventory.ini` and add:

```ini
[minio_servers]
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
│       └── minio_servers.yml
├── playbooks/
│   ├── installMinIo.yml
│   └── installMinIo.md
└── roles/
    └── minio/
        ├── tasks/
        │   └── main.yml
        ├── defaults/
        │   └── main.yml
        ├── templates/
        │   └── minio.service.j2
        ├── handlers/
        │   └── main.yml
        └── README.md
```

### Step 3: Prepare Environment Variables (on Ansible Server)

Set the required environment variables on your Ansible control server:

```bash
# Required variables
export MINIO_SECRET_KEY="your_secret_key_here"
```

_Note: A group variables file for the `minio_servers` with above vars already exist under `inventory/group_vars/minio_servers.yml`_

### Step 4: Run the Playbook 

HINT: Use root to get the latest pull under `root@ansible01:/home/infraadmin/observability#` and later switch to `infraadmin` role to run the playbook

#### Basic Execution
```bash
# Make sure you are under `observability`
pwd
#### Dry Run (check what would happen)
# Check what the playbook would do without making changes
ansible-playbook -i inventory/inventory.ini playbooks/installMinIo.yml --limit=minio_servers --check

# Finally run with verbose output
ansible-playbook -i inventory/inventory.ini playbooks/installMinIo.yml -vvv --limit=minio_servers 
```

## What the Playbook Does

### 1. User and System Setup
- Creates a dedicated `minio` system user with no login shell
- Sets up proper file descriptor limits

### 2. MinIO Installation
- Downloads MinIO binary from official source
- Installs it to `/usr/local/bin/minio`
- Sets proper ownership and permissions

### 3. Data Directory Setup
- Creates data directory (default: `/data/minio`)
- Sets proper ownership to minio user
- Configures appropriate permissions

### 4. Service Configuration
- Creates systemd service file
- Configures environment variables for credentials
- Enables and starts the service

### 5. Health Verification
- Waits for MinIO to be ready
- Displays installation summary with access information

## Verification

After running the playbook, verify the setup:

```bash
# Check service status
ansible minio_servers -i inventory/inventory.ini -a "systemctl status minio"

# Check if MinIO is responding
ansible minio_servers -i inventory/inventory.ini -a "curl -s http://localhost:9000/minio/health/live"

# Check data directory permissions
ansible minio_servers -i inventory/inventory.ini -a "ls -la {{ minio_data_dir }}"

# Check MinIO binary
ansible minio_servers -i inventory/inventory.ini -a "sudo -u {{ minio_user }} /usr/local/bin/minio --version"
```

## Access Information

After successful installation, MinIO will be available at:

- **API Endpoint**: `http://YOUR_SERVER_IP:9000`
- **Web Console**: `http://YOUR_SERVER_IP:9001`
- **Access Key**: `minioadmin` (default) or your custom key
- **Secret Key**: `minioadmin123` (default) or your custom key

## Troubleshooting

### Common Issues

1. **Service won't start**: Check logs with `sudo journalctl -u minio`
2. **Permission denied**: Ensure data directory is owned by minio user
3. **Port already in use**: Check if ports 9000/9001 are available
4. **Binary download fails**: Verify internet connectivity

### Debug Commands

```bash
# Check MinIO logs
ansible minio_servers -i inventory/inventory.ini -a "journalctl -u minio -f"

# Test MinIO binary
ansible minio_servers -i inventory/inventory.ini -a "sudo -u {{ minio_user }} /usr/local/bin/minio --version"

# Check file descriptors limit
ansible minio_servers -i inventory/inventory.ini -a "ulimit -n"

# Check if ports are in use
ansible minio_servers -i inventory/inventory.ini -a "netstat -tlnp | grep -E ':(9000|9001)'"
```

## Security Notes

⚠️ **IMPORTANT**: The default credentials are for development only!

- Change `minio_access_key` and `minio_secret_key` in production
- Use environment variables for sensitive data
- Ensure proper firewall rules for ports 9000 and 9001
- The MinIO user has no login shell for security
- Consider using SSL/TLS for production deployments

## Next Steps

After installation, you may want to:

1.. **Create buckets** and set up access policies [DONE]
2. **Integrate with applications** that need S3-compatible storage [Done]
3. **Configure SSL/TLS** for secure access [TO:DO]
4. **Set up backup strategies** for your data [TO:DO]
5. **Configure monitoring** and alerting [TO:DO]