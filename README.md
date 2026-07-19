# Grafana Observability Stack - Ansible Repository

This repository contains Ansible playbooks and roles for deploying and managing the Grafana Observability Stack including Grafana, Loki, MinIO, Prometheus, and SonarQube.

## Architecture Overview

- **Grafana**: Visualization and dashboarding (10.24.12.16)
- **Prometheus**: Metrics collection and alerting (192.168.253.47) - *Manually installed*
- **Loki**: Log aggregation (10.24.13.28 - non-prod, 10.24.13.18 - prod)
- **MinIO**: Object storage for Loki (10.24.13.27)
- **SonarQube**: Code quality and security analysis (10.24.12.7) - *Docker-based*
- **Tempo**: Distributed tracing - *Planned for future deployment*

## Directory Structure

```
.
├── ansible.cfg              # Ansible configuration
├── inventory/               # Inventory files
│   ├── inventory.ini       # Main inventory file
│   └── group_vars/         # Group variables
│       ├── all.yml
│       ├── grafana_servers.yml
│       ├── loki_servers.yml
│       ├── minio_servers.yml
│       └── sonarqube_servers.yml
├── playbooks/              # Ansible playbooks
│   ├── installGrafana.yml  # Grafana installation
│   ├── installGrafana.md   # Grafana documentation
│   ├── installLoki.yml     # Loki installation
│   ├── installLoki.md      # Loki documentation
│   ├── installMinIo.yml    # MinIO installation
│   ├── installMinIo.md     # MinIO documentation
│   ├── installSonarQubeDocker.yml  # SonarQube Docker installation
│   └── installSonarQubeDocker.md   # SonarQube documentation
├── roles/                  # Custom roles
│   ├── common/            # Common tasks
│   ├── grafana/           # Grafana role
│   ├── loki/              # Loki role
│   ├── minio/             # MinIO role
│   └── sonarqube-docker/  # SonarQube Docker role
├── requirements.yml        # Galaxy requirements
└── .gitignore             # Git ignore file
```

## Getting Started

1. **Set up environment variables:**
   ```bash
   export CF_TOKEN=your_cloudflare_token
   export DOMAIN=your_domain.com
   export MINIO_SECRET_KEY=your_minio_secret_key
   export LOKI_LOG_RETENTION_PERIOD_NON_PROD=170h
   export LOKI_LOG_RETENTION_PERIOD_PROD=720h
   export POSTGRES_PASSWORD=your_postgres_password
   ```

2. **Update inventory:**
   Edit `inventory/inventory.ini` to match your infrastructure.

3. **Deploy components:**
   ```bash
   # Deploy MinIO first (required for Loki)
   ansible-playbook -i inventory/inventory.ini playbooks/installMinIo.yml
   
   # Deploy Loki
   ansible-playbook -i inventory/inventory.ini playbooks/installLoki.yml
   
   # Deploy Grafana
   ansible-playbook -i inventory/inventory.ini playbooks/installGrafana.yml
   
   # Deploy SonarQube (Docker-based)
   ansible-playbook -i inventory/inventory.ini playbooks/installSonarQubeDocker.yml
   ```

## Configuration

- `ansible.cfg`: Main Ansible configuration
- `inventory/inventory.ini`: Host and group definitions
- `inventory/group_vars/`: Variables for groups
- `inventory/host_vars/`: Variables for specific hosts

## Environment Variables

The playbooks use environment variables for sensitive configuration:

- `CF_TOKEN`: Cloudflare API token for DNS management
- `DOMAIN`: Domain name for Grafana
- `MINIO_SECRET_KEY`: MinIO secret key
- `LOKI_LOG_LEVEL`: Loki logging level
- `LOKI_LOG_RETENTION_PERIOD_NON_PROD`: Retention period for non-prod logs
- `LOKI_LOG_RETENTION_PERIOD_PROD`: Retention period for prod logs
- `POSTGRES_PASSWORD`: PostgreSQL password for SonarQube database

## Deployment Order

1. **MinIO** - Object storage backend
2. **Loki** - Log aggregation (depends on MinIO)
3. **Grafana** - Visualization (connects to Loki and Prometheus)
4. **SonarQube** - Code quality analysis (independent, Docker-based)

## Useful Commands

```bash
# Check syntax
ansible-playbook --syntax-check playbooks/installGrafana.yml

# Dry run
ansible-playbook --check playbooks/installLoki.yml

# Run on specific hosts
ansible-playbook playbooks/installMinIo.yml --limit "minio_servers"

# Deploy SonarQube
ansible-playbook playbooks/installSonarQubeDocker.yml --limit "sonarqube_servers"

# Test specific component
ansible grafana_servers -i inventory/inventory.ini -m ping
```