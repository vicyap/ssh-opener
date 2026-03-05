# ssh-opener

Open URLs on a local machine's browser from a headless remote over SSH. Automatically sets up reverse port forwarding for OAuth callbacks.

## The problem

When a CLI tool on a headless server starts an OAuth flow:

1. It opens a URL like `https://accounts.google.com/...?redirect_uri=http://localhost:12345/callback`
2. You copy the URL and paste it in your local browser
3. You authenticate, but the callback redirects to `localhost:12345`
4. That hits your local machine -- not the headless server where the OAuth listener is running
5. You have to manually set up port forwarding and retry

ssh-opener fixes this. Set it as `$BROWSER` on the headless machine and the entire flow works automatically.

## How it works

When a CLI tool calls `$BROWSER`:

1. ssh-opener parses the `redirect_uri` query parameter to find the OAuth callback port
2. Sets up a reverse SSH tunnel so `localhost:PORT` on your local machine forwards to `localhost:PORT` on the headless server
3. Opens the URL in your local machine's browser via SSH

## Requirements

- **Remote machine**: Linux (headless), bash, python3, ssh client
- **Local machine**: macOS with Remote Login enabled
- Both machines reachable over the network (e.g. same Tailscale tailnet)

## Setup

### 1. Enable Remote Login on macOS

System Settings > General > Sharing > Remote Login

"Allow full disk access for remote users" is **not** required.

### 2. Authorize the remote machine's SSH key on macOS

If the remote machine doesn't have an SSH key yet:

```bash
# on the remote machine
ssh-keygen -t ed25519
```

Copy the public key to the local machine:

```bash
# on the local machine
echo '<paste contents of ~/.ssh/id_ed25519.pub from remote>' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 3. Install ssh-opener on the remote machine

```bash
git clone https://github.com/vicyap/ssh-opener.git ~/code/vicyap/ssh-opener
```

Add it to your PATH. For example, symlink into a directory that's already in PATH:

```bash
ln -s ~/code/vicyap/ssh-opener/ssh-opener ~/.dotfiles/bin/ssh-opener
```

Or add the repo directory to PATH:

```bash
export PATH="$HOME/code/vicyap/ssh-opener:$PATH"
```

### 4. Configure SSH on the remote machine

Add an entry for your local machine to `~/.ssh/config` (see [ssh-config.example](ssh-config.example)):

```
Host my-laptop
    HostName <tailscale-hostname-or-ip>
    User <mac-username>
    ControlMaster auto
    ControlPath ~/.ssh/sockets/%r@%h-%p
    ControlPersist 600
```

Create the sockets directory:

```bash
mkdir -p ~/.ssh/sockets
```

### 5. Set environment variables on the remote machine

```bash
# In ~/.secrets, ~/.zshrc, ~/.bashrc, or equivalent
export SSH_OPENER_LOCALHOST="my-laptop"  # must match the SSH config Host
export BROWSER="ssh-opener"
```

The `BROWSER` export should only be set on headless machines. A convenient guard:

```bash
if [[ -z "$DISPLAY" && -z "$WAYLAND_DISPLAY" && "$(uname)" != "Darwin" ]]; then
  export BROWSER="ssh-opener"
fi
```

### 6. Test

```bash
# Should open example.com in your local browser
ssh-opener https://example.com

# Should set up a reverse tunnel on port 12345 AND open the URL
ssh-opener "https://example.com/auth?redirect_uri=http%3A%2F%2Flocalhost%3A12345%2Fcallback"
```

## License

MIT
