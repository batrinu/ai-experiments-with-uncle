```
 ____________________________________________________________________
|                                                                    |
|   #####  #####  #####  #   #  #####  #####                         |
|   #      #      #   #  #   #  #      #   #    U B U N T U          |
|   #####  ####   #####  #   #  ####   #####                         |
|       #  #      # #     # #   #      # #       A G E N T I C       |
|   #####  #####  #  ##    #    #####  #  ##     R I G                |
|                                                                    |
|====================================================================|
|   THE ALL-IN-ONE SETUP GUIDE FOR YOUR AI WORKBENCH                 |
|   Desktop Environment + Claude Code + Docker + Goodies             |
|   v1.0 .......... for Ubuntu Server 22.04 / 24.04 LTS             |
|____________________________________________________________________|

           "Read me first. Type carefully. Reboot when told."
```

```
====================================================================
 TABLE OF CONTENTS
====================================================================
  PHASE 0 ... BEFORE YOU BEGIN (read this)
  PHASE 1 ... SYSTEM UPDATE & HOUSEKEEPING
  PHASE 2 ... A SANE USER + BASIC SECURITY
  PHASE 3 ... THE DESKTOP ENVIRONMENT (XFCE)
  PHASE 4 ... REMOTE DESKTOP (so you can SEE it)
  PHASE 5 ... THE TOOLBOX (git, build tools, tmux, etc.)
  PHASE 6 ... NODE.JS via NVM (for npm goodies & MCP)
  PHASE 7 ... CLAUDE CODE CLI
  PHASE 8 ... DOCKER + DOCKER COMPOSE
  PHASE 9 ... EXTRA AGENTIC GOODIES (optional but nice)
  PHASE 10 .. FINAL CHECK & SHAKEDOWN
  APPENDIX A. TROUBLESHOOTING
  APPENDIX B. HANDY COMMANDS CHEAT SHEET
====================================================================
```


```
//==================================================================\\
||  PHASE 0 :: BEFORE YOU BEGIN                                      ||
\\==================================================================//
```

Things to have ready before typing a single command:

  [ ] A Ubuntu Server install that boots and you can log into
  [ ] The machine's IP address (run:  ip a  )
  [ ] An Anthropic account (Pro/Max subscription OR API credits)
  [ ] A second machine to remote in from (your uncle's laptop)
  [ ] Patience and a cup of coffee

NOTE ON COMMANDS:
  Lines starting with  $   = run as your normal user
  Lines starting with  #   = run as root / with sudo
  Don't type the  $  or  #  themselves.


```
//==================================================================\\
||  PHASE 1 :: SYSTEM UPDATE & HOUSEKEEPING                          ||
\\==================================================================//
```

First, always, every time: refresh the package lists and upgrade.

  $ sudo apt update
  $ sudo apt upgrade -y

Install a couple of essentials we'll lean on throughout:

  $ sudo apt install -y curl wget ca-certificates gnupg lsb-release \
      software-properties-common apt-transport-https

Reboot if the kernel got updated (it'll usually tell you):

  $ sudo reboot

  ...go refill the coffee, log back in, continue.


```
//==================================================================\\
||  PHASE 2 :: A SANE USER + BASIC SECURITY                          ||
\\==================================================================//
```

If your uncle is already logged in as a normal (non-root) user with
sudo rights, skip to the firewall part. Otherwise, create one:

  # adduser alex
  # usermod -aG sudo alex

Then log out and back in as that user.

-- THE FIREWALL (UFW) ----------------------------------------------
Turn it on, but DO NOT lock yourself out. Allow SSH first!

  $ sudo ufw allow OpenSSH
  $ sudo ufw enable
  $ sudo ufw status verbose

We'll open more ports later (remote desktop) as needed.

-- TIP: KEEP IT PATCHED --------------------------------------------
Let the box install security updates on its own:

  $ sudo apt install -y unattended-upgrades
  $ sudo dpkg-reconfigure --priority=low unattended-upgrades


```
//==================================================================\\
||  PHASE 3 :: THE DESKTOP ENVIRONMENT (XFCE)                        ||
\\==================================================================//
```

A server has no GUI by default. We want a LIGHTWEIGHT desktop so the
machine stays snappy and leaves RAM for the actual AI work. XFCE is
the classic, rock-solid, low-fat choice.

  $ sudo apt install -y xfce4 xfce4-goodies

  (When asked about a display manager, lightdm is fine. Pick it.)

WHY XFCE AND NOT GNOME?
  GNOME is pretty but heavy. On a work server you want resources going
  to Docker containers and agents, not desktop eye-candy. XFCE sips
  RAM and never gets in the way. (If your uncle insists on something
  flashier later, LXQt or KDE are alternatives -- but start lean.)

A few nice-to-haves for actually using the desktop:

  $ sudo apt install -y firefox-esr file-roller mousepad


```
//==================================================================\\
||  PHASE 4 :: REMOTE DESKTOP (so you can SEE it)                    ||
\\==================================================================//
```

The server is probably headless (no monitor). To use that shiny new
desktop from another computer, install XRDP. Then your uncle can
connect with Windows "Remote Desktop", or any RDP client on Mac/Linux.

  $ sudo apt install -y xrdp
  $ sudo systemctl enable --now xrdp

Tell XRDP to launch XFCE when someone logs in:

  $ echo "xfce4-session" > ~/.xsession

Add XRDP's user to the ssl-cert group (fixes a common black-screen):

  $ sudo adduser xrdp ssl-cert
  $ sudo systemctl restart xrdp

Open the RDP port in the firewall (3389):

  $ sudo ufw allow 3389/tcp

-- HOW TO CONNECT --------------------------------------------------
  From Windows: open "Remote Desktop Connection", type the server IP,
                connect, then log in with the Linux username/password.
  From Mac:     install "Windows App" (formerly MS Remote Desktop).
  From Linux:   use Remmina (sudo apt install remmina).

  >>> SECURITY NOTE <<<
  RDP open to the whole internet is a bad idea. If this server is only
  reached over a home/office LAN, you're fine. If it's exposed online,
  put RDP behind a VPN (WireGuard/Tailscale) or SSH tunnel instead of
  opening 3389 to the world.


```
//==================================================================\\
||  PHASE 5 :: THE TOOLBOX (git, build tools, tmux, etc.)            ||
\\==================================================================//
```

The bread-and-butter dev tools every agentic workflow expects:

  $ sudo apt install -y git build-essential tmux htop \
      ripgrep fd-find jq unzip tree neovim

WHAT THESE ARE FOR:
  git           - version control, agents clone & commit constantly
  build-essential - compilers (gcc, make) many tools need to build
  tmux          - keep sessions alive after you disconnect (KEY for
                  long-running agents -- detach and they keep going)
  htop          - pretty system monitor
  ripgrep (rg)  - blazing-fast code search; agents love it
  fd-find       - fast file finder
  jq            - slice & dice JSON from the command line
  neovim        - a real text editor for quick edits

Set your git identity so commits aren't anonymous:

  $ git config --global user.name  "Uncle Alex"
  $ git config --global user.email "uncle@example.com"


```
//==================================================================\\
||  PHASE 6 :: NODE.JS via NVM (for npm goodies & MCP)               ||
\\==================================================================//
```

Claude Code's native installer does NOT need Node. BUT -- a huge chunk
of agentic ecosystem tooling (MCP servers, helper CLIs) ships as npm
packages. So installing Node is strongly recommended.

Use NVM (Node Version Manager) -- it installs Node in your home dir,
which avoids the classic "permission denied / sudo npm" headaches.

  $ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

Reload your shell so nvm is available:

  $ source ~/.bashrc

Install the current Long-Term-Support version of Node:

  $ nvm install --lts
  $ nvm use --lts
  $ node --version      (should print v22.x or similar)
  $ npm --version

  RULE OF THUMB: never run  sudo npm install -g ...  -- with nvm you
  never need sudo for npm. If a guide tells you to sudo npm, ignore it.


```
//==================================================================\\
||  PHASE 7 :: CLAUDE CODE CLI                                       ||
\\==================================================================//
```

This is the main event. The RECOMMENDED method is now the native
installer -- one command, no Node.js required, and it auto-updates
itself in the background.

-- OPTION A: NATIVE INSTALLER (recommended) ------------------------

  $ curl -fsSL https://claude.ai/install.sh | bash

Then close and reopen your terminal (or run  source ~/.bashrc  ) so
the new PATH takes effect. Verify:

  $ claude --version

-- OPTION B: via npm (if you prefer, needs Node from Phase 6) -------

  $ npm install -g @anthropic-ai/claude-code
  $ claude --version

-- FIRST RUN & LOGIN -----------------------------------------------
Hop into any project folder and launch it:

  $ mkdir -p ~/projects/hello && cd ~/projects/hello
  $ claude

The first launch walks you through authentication. On a desktop
session it can open a browser to sign in. On a pure-headless box it
will give you a URL/code to authenticate from another device, OR you
can set an API key instead:

  $ export ANTHROPIC_API_KEY="sk-ant-..."
  (put that line in ~/.bashrc to make it stick)

Run the built-in diagnostic any time things feel off:

  $ claude doctor

  >>> A NOTE ON COST <<<
  Installing is free. Running it consumes your Anthropic subscription
  allowance or API credits. Good to know before turning loose an agent
  that runs for an hour.


```
//==================================================================\\
||  PHASE 8 :: DOCKER + DOCKER COMPOSE                               ||
\\==================================================================//
```

Docker lets agents (and you) run things in clean, isolated, throwaway
containers -- perfect for "I want to test this sketchy code without
nuking my machine." Install from Docker's official repo, not the old
apt version.

-- ADD DOCKER'S OFFICIAL REPO --------------------------------------

  $ sudo install -m 0755 -d /etc/apt/keyrings
  $ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
      -o /etc/apt/keyrings/docker.asc
  $ sudo chmod a+r /etc/apt/keyrings/docker.asc

  $ echo "deb [arch=$(dpkg --print-architecture) \
signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
    | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

-- INSTALL THE ENGINE + COMPOSE ------------------------------------

  $ sudo apt update
  $ sudo apt install -y docker-ce docker-ce-cli containerd.io \
      docker-buildx-plugin docker-compose-plugin

-- RUN DOCKER WITHOUT SUDO -----------------------------------------
Add yourself to the docker group, then LOG OUT and back in (or reboot)
for it to take effect:

  $ sudo usermod -aG docker $USER
  $ newgrp docker            (applies it to the current shell now)

-- TEST IT ---------------------------------------------------------

  $ docker run hello-world
  $ docker compose version

  >>> SECURITY NOTE <<<
  Being in the docker group is effectively root access. Only do this
  for trusted users. That's fine for your uncle's own workstation.


```
//==================================================================\\
||  PHASE 9 :: EXTRA AGENTIC GOODIES (optional but nice)            ||
\\==================================================================//
```

None of these are required, but they make agentic life smoother:

-- PYTHON + uv (fast Python package manager) -----------------------
Lots of AI tooling is Python. uv is a modern, fast pip/venv replacer:

  $ sudo apt install -y python3 python3-pip python3-venv
  $ curl -LsSf https://astral.sh/uv/install.sh | sh

-- pipx (run Python CLI tools in isolation) ------------------------

  $ sudo apt install -y pipx
  $ pipx ensurepath

-- GitHub CLI (auth + repos from the terminal) ---------------------

  $ (type -p wget >/dev/null || sudo apt install wget -y)
  $ sudo mkdir -p -m 755 /etc/apt/keyrings
  $ wget -qO- https://cli.github.com/packages/githubcli-archive-keyring.gpg \
      | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null
  $ sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
  $ echo "deb [arch=$(dpkg --print-architecture) \
signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] \
https://cli.github.com/packages stable main" \
      | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
  $ sudo apt update && sudo apt install -y gh
  $ gh auth login

-- A NICER TERMINAL LIFE -------------------------------------------
  $ sudo apt install -y zsh
  (and if your uncle likes a fancy shell, look up "oh-my-zsh")

-- VS CODE (if using the desktop for editing) ----------------------
Easiest path is to install it via the desktop's software, OR grab the
.deb from https://code.visualstudio.com and:
  $ sudo apt install -y ./code_*.deb


```
//==================================================================\\
||  PHASE 10 :: FINAL CHECK & SHAKEDOWN                              ||
\\==================================================================//
```

Run these and make sure each prints a version / sensible output:

  $ node --version          # Node.js
  $ npm --version           # npm
  $ claude --version        # Claude Code
  $ docker run hello-world  # Docker
  $ git --version           # git
  $ tmux -V                 # tmux

THE "DOES IT ACTUALLY WORK" TEST:
  1. RDP into the desktop from another machine -> see XFCE.   [PASS?]
  2. Open a terminal, run  claude  in a project folder.       [PASS?]
  3. Ask it something tiny like "list the files here".        [PASS?]
  4. Run a container:  docker run -it ubuntu bash             [PASS?]

If all four pass -- congratulations. The rig is live.


```
//==================================================================\\
||  APPENDIX A :: TROUBLESHOOTING                                    ||
\\==================================================================//
```

PROBLEM: XRDP shows a black/blank screen after login.
  FIX: Make sure ~/.xsession says  xfce4-session , and that you ran
       'sudo adduser xrdp ssl-cert' then restarted xrdp. Also confirm
       you are NOT logged into XFCE locally at the same time -- XRDP
       and a local session fight over the same user.

PROBLEM: 'claude: command not found' right after install.
  FIX: Close and reopen the terminal, or run  source ~/.bashrc .
       The installer adds Claude to your PATH but the current shell
       hasn't reloaded it yet.

PROBLEM: 'docker: permission denied' / needs sudo every time.
  FIX: You added yourself to the docker group but didn't re-login.
       Run  newgrp docker , or just log out and back in.

PROBLEM: npm wants sudo / EACCES permission errors.
  FIX: You're not using nvm's Node. Don't sudo. Reinstall Node via
       nvm (Phase 6) so it lives in your home directory.

PROBLEM: Can't RDP in at all.
  FIX: Check  sudo ufw status  -- is 3389 allowed? Is the server's IP
       what you think it is ( ip a )? Is xrdp running
       ( systemctl status xrdp )?

PROBLEM: Claude Code asks to authenticate but there's no browser.
  FIX: Either use the device-code flow it offers, or set
       ANTHROPIC_API_KEY in ~/.bashrc and re-run.


```
//==================================================================\\
||  APPENDIX B :: HANDY COMMANDS CHEAT SHEET                         ||
\\==================================================================//
```

SYSTEM
  sudo apt update && sudo apt upgrade -y   update everything
  htop                                     watch CPU/RAM live
  ip a                                     find the IP address
  sudo reboot                              restart the box

TMUX (keep agents alive after you disconnect)
  tmux new -s work        start a named session
  Ctrl-b  then  d         detach (leaves it running)
  tmux attach -t work     come back to it later
  tmux ls                 list running sessions

CLAUDE CODE
  claude                  start it in the current folder
  claude doctor           run diagnostics
  claude --version        check the version
  /help     (inside it)   list in-app commands

DOCKER
  docker ps               list running containers
  docker ps -a            list ALL containers
  docker images           list downloaded images
  docker compose up -d    start a compose stack in background
  docker compose down     stop & remove it
  docker system prune     reclaim disk from junk (careful!)

FIREWALL
  sudo ufw status verbose  see open ports
  sudo ufw allow <port>    open a port
  sudo ufw delete allow <port>  close it again


```
 ____________________________________________________________________
|                                                                    |
|   END OF FILE.  GO BUILD SOMETHING.                                |
|                                                                    |
|   Tip: keep this guide open in one window while you work the       |
|   other. Type slowly. Read the errors -- they usually tell you     |
|   exactly what's wrong.                                            |
|____________________________________________________________________|
```
