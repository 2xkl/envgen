# Environment Generator

Remote environment management with Copilot skill generation.

## Prerequisites

```bash
sudo apt-get install sshpass
pip install pywinrm  # optional, for Windows command execution
```

## Usage

### 1. Create config

```bash
cp example-env.json myenv.json
# Edit myenv.json with your environment details
```

### 2. Generate

```bash
./envgen myenv.json
```

### 3. Set credentials

```bash
export MYENV_JUMP_PASS="jumpbox-password"
export MYENV_SSH_PASS="linux-password"
export MYENV_WINRM_PASS="windows-password"
```

### 4. Connect

```bash
# List hosts
./generated/myenv --list

# SSH to Linux
./generated/myenv web1
./generated/myenv web1 "hostname"

# WinRM to Windows
./generated/myenv --tunnel db1
./generated/myenv --winrm db1 "hostname"

# Jumpbox
./generated/myenv --jump
```

## Config format

```json
{
  "name": "myenv",
  "jumpbox": {"ip": "10.0.0.1", "port": 22},
  "auth": {
    "jumpbox": {"user": "jumpuser", "password_env": "MYENV_JUMP_PASS"},
    "linux": {"user": "admin", "password_env": "MYENV_SSH_PASS"},
    "windows": {"user": "DOMAIN\\Admin", "password_env": "MYENV_WINRM_PASS"}
  },
  "hosts": [
    {"name": "web1", "ip": "10.0.1.10", "os": "linux", "role": "webserver"},
    {"name": "db1", "ip": "10.0.1.20", "os": "windows", "role": "database", "winrm_port": 5985}
  ]
}
```

## Generated files

```
generated/
├── myenv           # Wrapper script
├── myenv.SKILL.md  # Copilot skill (copy to repo)
└── myenv.json      # Config copy
```
