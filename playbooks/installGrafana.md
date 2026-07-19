# Instructions for Running installGrafana.yml

This document provides comprehensive instructions for running the `installGrafana.yml` playbook to install and configure Grafana Visualization Platform.

## Overview

The `installGrafana.yml` playbook:
1. Installs Grafana from official APT repository
2. Configures Grafana with custom settings
3. Sets up Google OAuth authentication (optional)
4. Configures Cloudflare DNS management
5. Sets up SSL/TLS certificates
6. Configures datasources (Prometheus, Loki)
7. Installs and configures plugins
8. Sets up backup and restore procedures

## Prerequisites

### 1. Server Requirements
- Ubuntu/Debian-based Linux server
- Accessible from Ansible Server
- Port 3000 available for Grafana web interface
- Internet connectivity for package installation

### 2. Required Variables
The playbook uses sensible defaults, but you can override them:

#### Environment Variables (Required)
```bash
# Cloudflare DNS Management
export CF_TOKEN="your_cloudflare_api_token"
export DOMAIN="your-domain.com"  # e.g., grafana.weareonwork.com
```

#### Optional Environment Variables
```bash
# Google OAuth Configuration (if using Google SSO)
export GOOGLE_CLIENT_ID="your_google_client_id"
export GOOGLE_CLIENT_SECRET="your_google_client_secret"
export GOOGLE_ALLOWED_DOMAINS="yourcompany.com,subdomain.com"
```

## Step-by-Step Instructions

### Step 1: Update Inventory File

Add your target server to the inventory. Edit `inventory/inventory.ini` and add:

```ini
[grafana_servers]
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
│       └── grafana_servers.yml
├── playbooks/
│   ├── installGrafana.yml
│   └── installGrafana.md
└── roles/
    └── grafana/
        ├── tasks/
        │   └── main.yml
        ├── defaults/
        │   └── main.yml
        └── handlers/
            └── main.yml
```

### Step 3: Prepare Environment Variables (on Ansible Server)

Set the required environment variables on your Ansible control server:

```bash
# Required variables
export CF_TOKEN="your_cloudflare_api_token"
export DOMAIN="grafana.weareonwork.com"

# Optional: Google OAuth (if using SSO)
export GOOGLE_CLIENT_ID="your_google_client_id"
export GOOGLE_CLIENT_SECRET="your_google_client_secret"
export GOOGLE_ALLOWED_DOMAINS="yourcompany.com"
```

_Note: A group variables file for the `grafana_servers` with above vars already exist under `inventory/group_vars/grafana_servers.yml`_

### Step 4: Run the Playbook 

HINT: Use root to get the latest pull under `root@ansible01:/home/infraadmin/observability#` and later switch to `infraadmin` role to run the playbook

#### Basic Execution
```bash
# Dry Run (check what would happen)
# Check what the playbook would do without making changes
ansible-playbook -i inventory/inventory.ini playbooks/installGrafana.yml --limit=grafana_servers --check

# Finally run with verbose output
ansible-playbook -i inventory/inventory.ini playbooks/installGrafana.yml -vvv --limit=grafana_servers
```

## What the Playbook Does

### 1. Installation and Setup
- Adds Grafana official APT repository
- Installs Grafana package and dependencies
- Ensures Grafana service is started and enabled
- Configures systemd service for automatic startup

### 2. Configuration Management
- Configures Grafana settings via configuration files
- Sets up custom configuration parameters
- Configures logging and data retention policies

### 3. Authentication Setup
- Configures Google OAuth integration (if enabled)
- Sets up SSO authentication flows
- Configures user management and permissions

### 4. DNS and SSL Management
- Integrates with Cloudflare for DNS management
- Sets up SSL/TLS certificates automatically
- Configures domain and subdomain management

### 5. Datasource Configuration
- Configures Prometheus datasource connection
- Sets up Loki datasource for log aggregation
- Configures datasource authentication and access

### 6. Plugin Management
- Installs essential Grafana plugins
- Configures plugin settings and permissions
- Manages plugin updates and compatibility

### 7. Backup and Restore
- Sets up automated backup procedures
- Configures restore mechanisms
- Documents manual backup/restore processes

## Verification

After running the playbook, verify the setup:

```bash
# Check service status
ansible grafana_servers -i inventory/inventory.ini -a "systemctl status grafana-server"

# Check if Grafana is responding
ansible grafana_servers -i inventory/inventory.ini -a "curl -s http://localhost:3000/api/health"

# Check Grafana version
ansible grafana_servers -i inventory/inventory.ini -a "grafana-server --version"

# Check configuration files
ansible grafana_servers -i inventory/inventory.ini -a "ls -la /etc/grafana/"

# Check data directory
ansible grafana_servers -i inventory/inventory.ini -a "ls -la /var/lib/grafana/"
```

## Access Information

After successful installation, Grafana will be available at:

- **Web Interface**: `https://grafana.weareonwork.com` (or your configured domain)
- **API Endpoint**: `https://grafana.weareonwork.com/api`
- **Health Check**: `https://grafana.weareonwork.com/api/health`
- **Default Admin**: `admin` / `admin` (change immediately!)

## Configuration Details

### Default Settings
- **Port**: 3000
- **Data Directory**: `/var/lib/grafana`
- **Config Directory**: `/etc/grafana`
- **Log Directory**: `/var/log/grafana`
- **Service**: `grafana-server`

### Authentication Options
- **Local Authentication**: Enabled by default
- **Google OAuth**: Configurable via environment variables
- **LDAP**: Can be configured manually
- **SAML**: Can be configured manually

### Datasources (Auto-configured)
- **Prometheus**: `http://192.168.253.47:9090`
- **Loki**: `http://10.24.13.28:3100` (non-prod) / `http://10.24.13.18:3100` (prod)

## Troubleshooting

### Common Issues

1. **Service won't start**: Check logs with `sudo journalctl -u grafana-server`
2. **Permission denied**: Ensure Grafana user owns data directories
3. **Port already in use**: Check if port 3000 is available
4. **SSL certificate issues**: Verify Cloudflare DNS configuration
5. **OAuth not working**: Check Google OAuth credentials and domain settings

### Debug Commands

```bash
# Check Grafana logs
ansible grafana_servers -i inventory/inventory.ini -a "journalctl -u grafana-server -f"

# Test Grafana binary
ansible grafana_servers -i inventory/inventory.ini -a "grafana-server --version"

# Check configuration syntax
ansible grafana_servers -i inventory/inventory.ini -a "grafana-server --config=/etc/grafana/grafana.ini --config:defaults"

# Check SSL certificate
ansible grafana_servers -i inventory/inventory.ini -a "curl -I https://grafana.weareonwork.com"

# Check datasource connectivity
ansible grafana_servers -i inventory/inventory.ini -a "curl -s http://192.168.253.47:9090/api/v1/status/config"
```

## Security Notes

⚠️ **IMPORTANT**: Secure your Grafana installation!

- Change default admin password immediately
- Use strong passwords for all user accounts
- Enable HTTPS/SSL for all connections
- Configure proper firewall rules for port 3000
- Use environment variables for sensitive OAuth credentials
- Regularly update Grafana and plugins
- Monitor access logs for suspicious activity

## Backup and Restore

### Automated Backup
The playbook sets up automated backup procedures for:
- Configuration files (`/etc/grafana/`)
- Data directory (`/var/lib/grafana/`)
- Log files (`/var/log/grafana/`)

### Manual Backup/Restore Process
```bash
# Create backup
sudo tar czvf grafana_backup.tar.gz /etc/grafana /var/lib/grafana /var/log/grafana

# Stop Grafana
sudo systemctl stop grafana-server

# Restore from backup
sudo tar xzvf grafana_backup.tar.gz -C /

# Fix ownership
sudo chown -R grafana:grafana /etc/grafana /var/lib/grafana /var/log/grafana

# Start Grafana
sudo systemctl start grafana-server
```

## Integration with Observability Stack

After installation, Grafana will automatically connect to:

1. **Prometheus** (192.168.253.47:9090) - Metrics visualization
2. **Loki** (10.24.13.28:3100 / 10.24.13.18:3100) - Log aggregation
3. **MinIO** (10.24.13.27:9000) - Object storage for dashboards

## Example Complete Workflow

```bash
# 1. Set environment variables
export CF_TOKEN="your_cloudflare_token"
export DOMAIN="grafana.weareonwork.com"

# 2. Navigate to project directory
cd /path/to/observability

# 3. Run the playbook
ansible-playbook -i inventory/inventory.ini playbooks/installGrafana.yml

# 4. Verify the setup
ansible grafana_servers -i inventory/inventory.ini -a "systemctl status grafana-server"

# 5. Access Grafana
curl -I https://grafana.weareonwork.com
```

## Next Steps

After installation, you may want to:

1. **Change default admin password** [CRITICAL]
2. **Configure additional datasources** [IN-PROGRESS]
3. **Import dashboard templates** [IN-PROGRESS]
4. **Set up alerting rules** [TO:DO]
5. **Configure user management** [TO:DO]
6. **Set up monitoring and health checks** [TO:DO]
7. **Configure backup automation** [TO:DO]
