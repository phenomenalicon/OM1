# WSL Setup Guide for Windows Users (OM1)

OM1 can run on Windows using WSL2 (Windows Subsystem for Linux). This guide covers the basic steps.

### Requirements
- Windows 10 (Build 19041+) or Windows 11
- Run in PowerShell (as admin): `wsl --install` to set up Ubuntu.

### Steps in Ubuntu (WSL terminal)
1. Update packages:

 sudo apt update -y && sudo apt upgrade -y
   sudo apt install -y portaudio19-dev ffmpeg alsa-utils git python3-pip curl


2. Install uv:
   
 curl -LsSf https://astral.sh/uv/install.sh | sh
   export PATH="$HOME/.local/bin:$PATH"
   sudo modprobe snd-dummy  # For dummy audio


3. Clone and prepare OM1:

   
 git clone https://github.com/OpenMind/OM1.git
   cd OM1
   git submodule update --init


4. Set up environment:

 uv venv
   source .venv/bin/activate
   uv pip install -r requirements.txt

   
5. Add API key:

 Add your API key:
   - Get your API key from https://portal.openmind.org (sign in → API Keys → Create API Key)
   - Copy env.example to .env:
     ```
     cp env.example .env
     ```
   - Open .env in a text editor (in WSL: `nano .env`)
   - Find the line `OM_API_KEY=` and add your **own** key after the = sign, like:
     ```
     OM_API_KEY=your_secret_key_here
     ```
     (Replace `your_secret_key_here` with the long code you copied from the portal. Keep it secret — never share it!)
   - Save and exit (Ctrl+O, Enter, Ctrl+X in nano).
     
6. Run Spot agent:
   
 uv run src/run.py spot --log-level INFO


For full details, screenshots, and voice setup: See community guide  
https://github.com/OxHanta/OpenMind-OM1-WSL-Guide

This fills the gap for Windows users in issue! thanks to @OxHanta for the original community guide.

