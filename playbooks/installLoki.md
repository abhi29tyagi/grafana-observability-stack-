# Instructions for Running installLoki.yml

This document provides comprehensive instructions for running the `installLoki.yml` playbook to install and configure Loki Log Aggregation System.

## Overview

The `installLoki.yml` playbook:
1. Creates a dedicated Loki system user
2. Downloads and installs the Loki binary
3. Creates configuration files and directories with proper permissions
4. Configures systemd service for automatic startup
5. Sets up log rotation and monitoring
6. Configures S3-compatible storage (MinIO) integration

## Prerequisites

### 1. Server Requirements
- Ubuntu/Debian-based Linux server
- Accessible from Ansible Server

### 2. Required Variables
The playbook uses sensible defaults, but you can override them:

#### Environment Variables (Optional)
```bash
# MinIO S3 Storage Configuration
export MINIO_SECRET_KEY="your_minio_secret_key_here"
```

## Step-by-Step Instructions

### Step 1: Update Inventory File

Add your target server to the inventory. Edit `inventory/inventory.ini` and add:

```ini
[loki_servers]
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
│       └── loki_servers.yml
├── playbooks/
│   ├── installLoki.yml
│   └── installLoki.md
└── roles/
    └── loki/
        ├── tasks/
        │   └── main.yml
        ├── defaults/
        │   └── main.yml
        └── templates/
            └── loki-config.yaml.j2
```

### Step 3: Prepare Environment Variables (on Ansible Server)

Set the required environment variables on your Ansible control server:

```bash
# Required variables
export MINIO_SECRET_KEY="your_minio_secret_key_here"
# Optional: Customize Loki settings
export LOKI_LOG_LEVEL="info"                    # Default: "info"
export LOKI_LOG_RETENTION_PERIOD_NON_PROD="168h"  # Default: "168h" (7 days)
export LOKI_LOG_RETENTION_PERIOD_PROD="720h"      # Default: "720h" (30 days)
```

_Note: A group variables file for the `loki_servers` with above vars already exist under `inventory/group_vars/loki_servers.yml`_

### Step 4: Run the Playbook 

HINT: Use root to get the latest pull under `root@ansible01:/home/infraadmin/observability#` and later switch to `infraadmin` role to run the playbook

#### Basic Execution
```bash
# Make sure you are under `observability`
pwd

#### Dry Run (check what would happen)
# Check what the playbook would do without making changes
ansible-playbook -i inventory/inventory.ini playbooks/installLoki.yml --limit=loki_servers --check

# Finally run with verbose output
ansible-playbook -i inventory/inventory.ini playbooks/installLoki.yml -vvv --limit=loki_servers
```

## What the Playbook Does

### 1. User and System Setup
- Creates a dedicated `loki` system user with no login shell
- Installs required dependencies (unzip)

### 2. Loki Installation
- Downloads Loki binary from official GitHub releases
- Installs it to `/usr/local/bin/loki`
- Sets proper ownership and permissions

### 3. Configuration Setup
- Creates configuration directory `/etc/loki`
- Generates Loki configuration file with S3 storage settings
- Creates data directories with proper permissions

### 4. Service Configuration
- Creates systemd service file
- Configures log output to `/var/log/loki/loki.log`
- Enables and starts the service

### 5. Storage Integration
- Configures S3-compatible storage (MinIO) integration
- Sets up log retention policies
- Configures TSDB shipper for efficient storage

### 6. Log Management
- Sets up log rotation using the common role
- Configures proper log file permissions

## Verification

After running the playbook, verify the setup:

```bash
# Check service status
ansible loki_servers -i inventory/inventory.ini -a "systemctl status loki"

# Check if Loki is responding
ansible loki_servers -i inventory/inventory.ini -a "curl -s http://localhost:3100/ready"

# Check Loki binary
ansible loki_servers -i inventory/inventory.ini -a "sudo -u loki /usr/local/bin/loki --version"

# Check configuration
ansible loki_servers -i inventory/inventory.ini -a "cat /etc/loki/loki-config.yaml"

# Check log files
ansible loki_servers -i inventory/inventory.ini -a "ls -la /var/log/loki/"
```

## Access Information

After successful installation, Loki will be available at:

- **HTTP API**: `http://YOUR_SERVER_IP:3100`
- **Ready Endpoint**: `http://YOUR_SERVER_IP:3100/ready`
- **Metrics Endpoint**: `http://YOUR_SERVER_IP:3100/metrics`
- **Log Files**: `/var/log/loki/loki.log`

## Configuration Details

### S3 Storage Configuration
- **S3 URL**: `http://10.24.13.27:9000` (MinIO server)
- **Non-Prod Bucket**: `loki-non-prod-logs`
- **Prod Bucket**: `loki-prod-logs`
- **Access Key**: `minioadmin`
- **Secret Key**: From environment variable or default

### Log Retention (Configurable)
- **Non-Prod**: 168 hours (7 days) 
- **Production**: 720 hours (30 days)

### Performance Limits
- **Ingestion Rate**: 8 MB/s
- **Burst Size**: 16 MB/s
- **Max Streams per User**: 10,000
- **Query Cache**: 100MB embedded cache with 24h validity
- **WAL Directory**: `/var/loki/wal` for write-ahead logging
- **Compaction**: 10-minute intervals with parallel processing

## Troubleshooting

### Common Issues

1. **Service won't start**: Check logs with `sudo journalctl -u loki`
2. **Permission denied**: Ensure data directories are owned by loki user
3. **S3 connection failed**: Verify MinIO server is accessible
4. **Port already in use**: Check if port 3100 is available

### Debug Commands

```bash
# Check Loki logs
ansible loki_servers -i inventory/inventory.ini -a "journalctl -u loki -f"

# Test Loki binary
ansible loki_servers -i inventory/inventory.ini -a "sudo -u loki /usr/local/bin/loki --version"

# Check configuration syntax
ansible loki_servers -i inventory/inventory.ini -a "sudo -u loki /usr/local/bin/loki -config.file=/etc/loki/loki-config.yaml -dry-run"

# Check S3 connectivity
ansible loki_servers -i inventory/inventory.ini -a "curl -s http://10.24.13.27:9000/minio/health/live"

# Check disk space
ansible loki_servers -i inventory/inventory.ini -a "df -h /var/loki"

# Check all Loki directories
ansible loki_servers -i inventory/inventory.ini -a "ls -la /var/loki/"
```

## Security Notes

⚠️ **IMPORTANT**: Secure your MinIO credentials!

- Change `loki_s3_access_key` and `loki_s3_secret_key` in production
- Use environment variables for sensitive data
- Ensure proper firewall rules for port 3100
- The Loki user has no login shell for security
- Consider using SSL/TLS for production deployments

## Integration with Grafana

After installation, you can add Loki as a data source in Grafana:

1. **URL**: `http://YOUR_SERVER_IP:3100`
2. **Access**: Server (default)
3. **Query Language**: LogQL

## Example Complete Workflow

```bash
# 1. Set environment variables
export MINIO_SECRET_KEY="mysecretkey123"
export LOKI_ENV="non_prod"

# 2. Navigate to project directory
cd /path/to/observability

# 3. Run the playbook
ansible-playbook -i inventory/inventory.ini playbooks/installLoki.yml

# 4. Verify the setup
ansible loki_servers -i inventory/inventory.ini -a "systemctl status loki"
```

## Next Steps

After installation, you may want to:

1. **Set up log retention policies** for compliance [Done]
2. **Integrate with Prometheus** for metrics collection [Done] 
3. **Configure log shipping** from your applications [IN-PROGRESS]
4. **Set up Grafana dashboards** for log visualization [IN-PROGRESS]
5. **Configure alerting** for log-based monitoring [TO:DO]