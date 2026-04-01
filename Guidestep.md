# Guidestep: Complete Setup, Installation, and Admin Login

This file is the full onboarding guide for running this project on a different device from scratch.

It covers:
- System requirements
- Python environment setup
- Required dependencies
- VS Code extensions
- WebUI startup
- Admin login methods
- Verification and troubleshooting

---

## 1. System Requirements

### Operating system
- Linux (Kali, Ubuntu, Debian recommended)
- macOS (most features work, capture/countermeasure features may differ)
- Windows (best through WSL2 for capture-heavy workflows)

### Required software
- Python 3.10+ (project requirements target Python 3.10+)
- `venv` support
- Git (recommended)
- Network tools for live capture workflows:
  - `dumpcap` or `tshark` (Wireshark suite)
  - `iptables` (for Linux countermeasures)

### Hardware baseline
- CPU: 2+ cores
- RAM: 4 GB minimum, 8 GB recommended
- Storage: at least 2 GB free

---

## 2. Clone / Download Project

```bash
git clone https://github.com/KarolAtkinson/SECIDS.git
cd SECIDS-CNN
```

If you downloaded a ZIP, extract it and open the extracted `SECIDS-CNN` folder.

---

## 3. Recommended One-Command Bootstrap

This is the easiest and safest setup path.

### Linux / Kali / macOS
```bash
./Launchers/bootstrap.sh
```

### Windows PowerShell
```powershell
.\Launchers\bootstrap.ps1
```

### Cross-platform direct
```bash
python Launchers/bootstrap_vscode.py
```

What this does:
- Creates `.venv_test`
- Upgrades pip
- Installs `requirements.txt`
- Writes VS Code extension recommendations to `.vscode/extensions.json`
- Offers to install recommended extensions (with your consent)

---

## 4. Manual Setup (if you do not use bootstrap)

```bash
python3 -m venv .venv_test
source .venv_test/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Windows PowerShell equivalent:
```powershell
python -m venv .venv_test
.\.venv_test\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

---

## 5. OS-Level Dependencies (Important)

For full live-capture and network workflows on Debian/Ubuntu/Kali:

```bash
sudo apt update
sudo apt install -y wireshark tshark iptables iproute2 net-tools
```

Notes:
- `pyshark` depends on `tshark` being installed and available in PATH.
- Live capture and blocking actions can require elevated privileges.

Optional capture capability without always using sudo:
```bash
sudo setcap cap_net_raw,cap_net_admin=eip "$(which dumpcap)"
```

Countermeasure passwordless sudo helper (optional):
```bash
sudo bash Countermeasures/setup_passwordless_sudo.sh
```

---

## 6. Required VS Code Extensions

Recommended by project bootstrap:
- `ms-python.python`
- `ms-python.vscode-pylance`
- `ms-python.debugpy`
- `ms-toolsai.jupyter`
- `ms-vscode.powershell`

Install manually (if needed):
```bash
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension ms-python.debugpy
code --install-extension ms-toolsai.jupyter
code --install-extension ms-vscode.powershell
```

If `code` is not in PATH, install VS Code shell command from Command Palette.

---

## 7. Start the WebUI

### Production server (recommended)
Linux/macOS:
```bash
source .venv_test/bin/activate
python3 WebUI/production_server.py
```

Windows PowerShell:
```powershell
.\.venv_test\Scripts\Activate.ps1
python WebUI\production_server.py
```

Then open:
- `http://127.0.0.1:8080/login`

Alternative launcher that opens dynamic login URL automatically:
```bash
./Launchers/webui-login
```

---

## 8. Admin Login Credentials (Critical)

This repository can behave differently depending on `Config/webui_users.json`.

### Case A: Fresh user DB (or deleted `Config/webui_users.json`)
Default seed users are created by the app:
- admin / `admin123`
- operator / `operator123`
- viewer / `viewer123`
- guest / `guest123`

### Case B: Existing bundled users file present
If `Config/webui_users.json` already exists, those accounts are used instead of default seed accounts.
In this repository, that file currently contains:
- `kali` (role: admin, password is hashed and not shown in plaintext)
- temporary guest users with plaintext passwords

If you need guaranteed admin access on a new machine, use one of the methods below.

---

## 9. Guaranteed Admin Access Methods

### Method 1 (recommended): reset to default seeded admin
1. Stop WebUI if running.
2. Rename or remove users file:

```bash
mv Config/webui_users.json Config/webui_users.json.bak
```

3. Start WebUI again.
4. Login with:
- username: `admin`
- password: `admin123`

5. Immediately change admin password after first login.

### Method 2: Force single-admin mode via environment variables
Useful when you want a known admin login without editing user DB first.

Linux/macOS:
```bash
export SECIDS_SINGLE_ADMIN_MODE=1
export SECIDS_SINGLE_ADMIN_USERNAME=admin
export SECIDS_SINGLE_ADMIN_PASSWORD='ChangeMeNow#2026'
source .venv_test/bin/activate
python3 WebUI/production_server.py
```

Then login with:
- username: `admin`
- password: `ChangeMeNow#2026`

### Method 3: edit `Config/webui_users.json` directly
Set an admin record with plaintext `password` field temporarily, login once, then change password through UI.

---

## 10. Verify Installation

### Quick Python health check
```bash
.venv_test/bin/python -c "import sys; print(sys.version)"
.venv_test/bin/python -c "import tensorflow as tf; print(tf.__version__)"
```

### Run system checker
```bash
.venv_test/bin/python Tools/system_checker.py
```

### Optional VS Code task shortcuts
- `Check: Virtual Environment`
- `Install: Python Dependencies`
- `Run: Enhanced Terminal UI`
- `Run: Project Cleanup Script`

---

## 11. First-Run Security Checklist

After first successful admin login:
- Change admin password immediately.
- Remove temporary plaintext passwords from `Config/webui_users.json` if any.
- Set a strong `SECIDS_WEB_SECRET` in environment for non-dev deployment.
- Keep WebUI behind trusted network/VPN if exposed beyond localhost.
- Avoid enabling public exposure until auth and firewall are verified.

---

## 12. Deployment Notes

### Render deployment settings (from `render.yaml`)
- Build: `pip install -r requirements.txt`
- Start: `python WebUI/production_server.py`
- Key env vars:
  - `SECIDS_WEB_HOST=0.0.0.0`
  - `SECIDS_WEB_PORT=8080`
  - `SECIDS_WEB_SECRET` (must be set securely)

### Local production-like run
```bash
SECIDS_WEB_HOST=0.0.0.0 SECIDS_WEB_PORT=8080 .venv_test/bin/python WebUI/production_server.py
```

---

## 13. Troubleshooting

### `ModuleNotFoundError` or missing package
```bash
source .venv_test/bin/activate
python -m pip install -r requirements.txt
```

### `waitress` missing
```bash
.venv_test/bin/pip install -r requirements.txt
```

### `tshark` not found (pyshark fails)
```bash
sudo apt install -y tshark
```

### Permission denied on capture
- Use sudo for capture commands, or
- Configure dumpcap capability:

```bash
sudo setcap cap_net_raw,cap_net_admin=eip "$(which dumpcap)"
```

### Cannot login as admin
- Use Section 9 Method 1 to reseed defaults (`admin/admin123`), or
- Use Section 9 Method 2 with `SECIDS_SINGLE_ADMIN_MODE`.

---

## 14. Minimal Fast Path (Linux)

If you want only the essentials:

```bash
./Launchers/bootstrap.sh
source .venv_test/bin/activate
mv Config/webui_users.json Config/webui_users.json.bak 2>/dev/null || true
python3 WebUI/production_server.py
```

Open `http://127.0.0.1:8080/login` and login with `admin / admin123`.

Change password immediately after login.
