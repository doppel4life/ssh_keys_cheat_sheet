***

# 🔐 Git + SSH with TWO GitHub Accounts (personal & work)

*A complete step‑by‑step guide with examples*

***

## 🎯 What this tutorial solves

*   Use **two different GitHub accounts** (`pers` and `work`)
*   Each account:
    *   Has its **own SSH key**
    *   Has its **own Git identity**
*   No password prompts
*   No key conflicts
*   Push the **same way every time**
*   Works perfectly on **Linux / WSL / fish**

***

## 🧠 Core idea (important)

SSH chooses **which key to use based on the hostname**.

So instead of fighting GitHub, we:

*   Create **SSH host aliases**
*   Example:
    *   `github-pers` → personal account
    *   `github-work` → work account

You then clone/push using:

```text
git@github-pers:USERNAME/REPO.git
git@github-work:ORG/REPO.git
```

This is the **clean, professional solution**.

***

# 1️⃣ Prerequisites

Make sure you have:

```bash
git --version
ssh -V
```

If missing:

```bash
sudo pacman -S git openssh
# or
sudo apt install git openssh-client
```

***

# 2️⃣ Configure Git (global defaults)

These are fallback values (can be overridden per repo later):

```bash
git config --global user.name "Your Name"
git config --global user.email "default@email.com"
```

Check:

```bash
git config --global --list
```

***

# 3️⃣ Generate one SSH key per account

Create the SSH directory if needed:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

***

## 🔑 Personal account key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_pers -C "personal@email.com"
```

Creates:

    ~/.ssh/id_ed25519_pers
    ~/.ssh/id_ed25519_pers.pub

***

## 🔑 Work account key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_work -C "work@email.com"
```

Creates:

    ~/.ssh/id_ed25519_work
    ~/.ssh/id_ed25519_work.pub

✅ Use a **passphrase** if possible.

***

# 4️⃣ Start ssh-agent (fish shell)

### One-time (current shell)

```fish
eval (ssh-agent -c)
```

Add both keys:

```fish
ssh-add ~/.ssh/id_ed25519_pers
ssh-add ~/.ssh/id_ed25519_work
```

Verify:

```fish
ssh-add -l
```

You should see **two keys**.

***

## ✅ Auto-start ssh-agent in fish (recommended)

Edit:

```bash
nano ~/.config/fish/config.fish
```

Add:

```fish
if not set -q SSH_AUTH_SOCK
    eval (ssh-agent -c)
    ssh-add ~/.ssh/id_ed25519_pers > /dev/null 2>&1
    ssh-add ~/.ssh/id_ed25519_work > /dev/null 2>&1
end
```

Restart your terminal.

***

# 5️⃣ SSH config: define account aliases (CRUCIAL)

Edit:

```bash
nano ~/.ssh/config
```

Add:

```ssh
# -------- Personal GitHub --------
Host github-pers
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_pers
    IdentitiesOnly yes

# -------- Work GitHub --------
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

Fix permissions:

```bash
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519_pers
chmod 600 ~/.ssh/id_ed25519_work
chmod 644 ~/.ssh/*.pub
```

***

# 6️⃣ Add SSH keys to GitHub

Copy **public** keys:

```bash
cat ~/.ssh/id_ed25519_pers.pub
cat ~/.ssh/id_ed25519_work.pub
```

Paste them into:

*   Personal GitHub → **Settings → SSH keys**
*   Work GitHub → **Settings → SSH keys**

***

# 7️⃣ Test SSH authentication

```bash
ssh -T git@github-pers
ssh -T git@github-work
```

Expected:

    Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.

If both show the same username → config is wrong.

***

# 8️⃣ Push an existing local repo to GitHub (most common case)

### Example: pushing a repo that already exists locally

```bash
cd ~/.config/fish
git init            # if not already a repo
git add .
git commit -m "first commit"
```

***

## 🔴 Common mistake (DON’T do this)

```bash
git remote add origin https://github.com/USERNAME/REPO.git
```

❌ GitHub does **not** allow password auth over HTTPS.

***

## ✅ Correct way (SSH + alias)

### Personal GitHub repo

```bash
git remote add origin git@github-pers:doppel4life/fish_config.git
git branch -M main
git push -u origin main
```

### Work GitHub repo

```bash
git remote add origin git@github-work:ORG/project.git
git branch -M main
git push -u origin main
```

✅ No username  
✅ No password  
✅ Uses correct SSH key automatically

***

# 9️⃣ Verify everything per repo

Inside the repo:

```bash
git remote -v
```

You should see:

    git@github-pers:...
    or
    git@github-work:...

Check identity:

```bash
git config user.name
git config user.email
```

***

# 🔥 (Optional) Pro setup: auto-select Git identity by folder

Edit `~/.gitconfig`:

```gitconfig
[user]
    name = Default Name
    email = default@email.com

[includeIf "gitdir:~/pers/"]
    path = ~/.gitconfig-pers

[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

Create:

```bash
nano ~/.gitconfig-pers
```

```gitconfig
[user]
    name = Doppel Pers
    email = doppel.pers@protonmail.com
```

```bash
nano ~/.gitconfig-work
```

```gitconfig
[user]
    name = Matthias Urset
    email = matthias.urset@company.com
```

✅ Any repo under `~/pers` or `~/work` **auto-uses the right identity**.

***

# ✅ Final checklist

✔ Two SSH keys  
✔ SSH aliases (`github-pers`, `github-work`)  
✔ ssh-agent auto-loads keys  
✔ GitHub accepts keys  
✔ Remotes use SSH aliases  
✔ Push works seamlessly

***

## 🧠 One rule to remember forever

> **SSH identity is chosen by hostname, not repository.**

If it breaks, check:

```bash
git remote -v
```

