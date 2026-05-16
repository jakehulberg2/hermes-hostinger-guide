# Hermes Agent Installation Guide for Hostinger

A step-by-step guide to install and run Hermes Agent on Hostinger hosting.

## Prerequisites

- A Hostinger account with shell/SSH access (VPS or higher plans)
- Basic knowledge of terminal/Linux commands
- Python 3.9 or higher already installed on your Hostinger server
- `pip` package manager available

## Installation Steps

### 1. SSH into Your Hostinger Server

```bash
ssh username@your-hostinger-ip.com
```

### 2. Install Required Dependencies

Update your system packages:

```bash
sudo apt update && sudo apt upgrade -y
```

Install Python development tools (if not already present):

```bash
sudo apt install -y python3-dev python3-pip git curl
```

### 3. Clone or Download Hermes Agent

Option A: Clone from GitHub (recommended):

```bash
git clone https://github.com/nousresearch/hermes-agent.git
cd hermes-agent
```

Option B: If cloning isn't available, download the source directly.

### 4. Install Python Dependencies

```bash
pip install -r requirements.txt
```

Or for a specific environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 5. Configure Hermes Agent

Create a `.env` file in the Hermes directory with your API keys:

```bash
nano .env
```

Add your configuration:

```
ANTHROPIC_API_KEY=your_key_here
GITHUB_TOKEN=your_github_token
NOTION_API_KEY=your_notion_key
# Add any other required API keys
```

Save and exit (`Ctrl+X`, then `Y`, then `Enter`).

### 6. Test the Installation

Run Hermes in test mode:

```bash
python hermes.py --version
```

Or start the agent:

```bash
python hermes.py
```

### 7. (Optional) Run as a Background Service

For persistent operation, create a systemd service:

```bash
sudo nano /etc/systemd/system/hermes.service
```

Add:

```ini
[Unit]
Description=Hermes Agent
After=network.target

[Service]
Type=simple
User=username
WorkingDirectory=/home/username/hermes-agent
ExecStart=/usr/bin/python3 -m hermes
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable hermes
sudo systemctl start hermes
systemctl status hermes
```

## Troubleshooting

- **Python version error:** Ensure `python3` is >= 3.9. Check with `python3 --version`
- **Module not found:** Try installing dependencies again: `pip install --upgrade -r requirements.txt`
- **Permission denied on SSH:** Contact Hostinger support to enable shell access for your account
- **Service won't start:** Check logs with `journalctl -u hermes -f`

## Support

For more information, visit:
- [Hermes Agent Documentation](https://hermes-agent.nousresearch.com/docs)
- [Nous Research GitHub](https://github.com/nousresearch)

## License

MIT License - See LICENSE file for details
