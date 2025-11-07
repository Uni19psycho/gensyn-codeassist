# gensyn-codeassist

# CodeAssist on a VPS using Private Tunnels
This is a strict, copy‑paste guide to run gensyn-ai/codeassist on a fresh Ubuntu VPS and access it privately from your local machine via SSH tunnels.

Works on Ubuntu 20.04/22.04+. 
Replace <VPS_IP> with your server IP.

# 1) SSH into the VPS
```bash
ssh root@<VPS_IP>
```

# 2) Install prerequisites (Docker, Python, git, screen, uv)
```bash
# Update
apt-get update
apt-get install -y ca-certificates curl gnupg lsb-release


# Docker (official repo)
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
> /etc/apt/sources.list.d/docker.list

apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker

docker --version
docker compose version



# Other deps
apt-get install -y git python3 python3-venv python3-pip build-essential screen


# uv (Astral)
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
```
# 3) Get the repo
```bash
git clone https://github.com/gensyn-ai/codeassist.git
cd codeassist
```
# 4) Run inside a screen (so it survives SSH)
```bash
screen -S codeassist
uv run run.py
# Might take a while depending on network speed. Leave this running, Detach with: Ctrl+a then d
```
<img width="1222" height="618" alt="image" src="https://github.com/user-attachments/assets/4e52c624-cc39-4cc2-ac26-ca3d4d0b8fb8" />

# On your local PC — open SSH tunnels (private access)
We have two Options here. (temporary & permanent solution)
For temporary and fast solution, Keep this terminal open while using CodeAssist.
```bash
ssh -L 127.0.0.1:3000:127.0.0.1:3000 \
-L 127.0.0.1:8000:127.0.0.1:8000 \
-L 127.0.0.1:8001:127.0.0.1:8001 \
-L 127.0.0.1:8008:127.0.0.1:8008 \
root@<VPS_IP>
```
Optional: resilient tunnels with autossh (Permanent solution).
On your local pc(WSL) install autossh 
```bash
sudo apt-get update
sudo apt-get install autossh
```
Then run:
```bash
eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_rsa
AUTOSSH_GATETIME=0 autossh -M 0 -f -NT \
-o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
-L 127.0.0.1:3000:127.0.0.1:3000 \
-L 127.0.0.1:8000:127.0.0.1:8000 \
-L 127.0.0.1:8001:127.0.0.1:8001 \
-L 127.0.0.1:8008:127.0.0.1:8008 \
root@<VPS_IP>
```
<img width="1506" height="1196" alt="image" src="https://github.com/user-attachments/assets/f0ff6939-f420-46ba-abdc-afed9f459389" />

# 7) Stop and let the private model complete its training.
Stop: In the screen session, press Ctrl+C.

Hugging Face uploads: set HF_TOKEN and ensure the VPS has strong, stable bandwidth for pushing models/datasets.
<img width="1217" height="807" alt="image" src="https://github.com/user-attachments/assets/e1e88703-81bf-400a-961f-4a28decfd0b4" />
