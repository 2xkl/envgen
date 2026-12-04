# PROD-EU Environment

**Description:** Production EU environment
**Generated:** 2026-12-04 22:42

## Quick Start

```bash
# Set credentials
export PROD_EU_JUMP_PASS="<jumpbox-password>"
export PROD_EU_SSH_PASS="<linux-password>"
export PROD_EU_WINRM_PASS="<windows-password>"

# List hosts
./generated/prod-eu --list

# Connect to Linux host
./generated/prod-eu <hostname>

# Execute command on Linux
./generated/prod-eu <hostname> "command"

# WinRM tunnel to Windows
./generated/prod-eu --tunnel <hostname>

# Execute on Windows
./generated/prod-eu --winrm <hostname> "command"
```

## Topology

```
You ──> [10.0.0.1] Jumpbox (SSH:22)
        │
        ├── Linux (SSH)
        │   └── [10.0.1.10] web1 - webserver (nginx, php-fpm)
        │   └── [10.0.1.11] web2 - webserver (nginx, php-fpm)
        │   └── [10.0.1.20] app1 - appserver (docker, java)
        │
        └── Windows (WinRM)
            └── [10.0.1.30] db1 - database (mssql)
            └── [10.0.1.40] dc1 - domain-controller (ad-ds, dns)
```

## Credentials

| System | User | Password Env |
|--------|------|-------------|
| Jumpbox | `yourjumpuser` | `PROD_EU_JUMP_PASS` |
| Linux (SSH) | `admin` | `PROD_EU_SSH_PASS` |
| Windows (WinRM) | `DOMAIN\Administrator` | `PROD_EU_WINRM_PASS` |

## Hosts

| Name | IP | OS | Role | Services | Ports |
|------|----|----|------|----------|-------|
| web1 | 10.0.1.10 | linux | webserver | nginx, php-fpm | 80, 443 |
| web2 | 10.0.1.11 | linux | webserver | nginx, php-fpm | 80, 443 |
| app1 | 10.0.1.20 | linux | appserver | docker, java | 8080, 8443 |
| db1 | 10.0.1.30 | windows | database | mssql | 1433 |
| dc1 | 10.0.1.40 | windows | domain-controller | ad-ds, dns | 389, 636, 53 |

## Common Commands

### Linux

```bash
# Service status
./prod-eu <host> 'systemctl status <service>'

# Logs
./prod-eu <host> 'journalctl -u <service> -n 100'

# Resources
./prod-eu <host> 'df -h && free -h'

# Processes
./prod-eu <host> 'ps aux --sort=-%cpu | head -20'
```

### Windows

```powershell
# Service status
Get-Service <name>

# Event logs
Get-EventLog -LogName Application -Newest 50

# Disk space
Get-PSDrive -PSProvider FileSystem

# Processes
Get-Process | Sort-Object CPU -Descending | Select-Object -First 20
```

---
*Generated for: prod-eu*
