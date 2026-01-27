# 🔑 GitHub Authentication Guide

GitHub requires a Personal Access Token (PAT) instead of your password for Git operations.

## Option 1: Create a Personal Access Token (Recommended)

### Step 1: Generate a Token

1. Go to **[github.com/settings/tokens](https://github.com/settings/tokens)**
2. Click **"Generate new token"** → **"Generate new token (classic)"**
3. Fill in the details:
   - **Note**: `Git Operations` (or any name you prefer)
   - **Expiration**: Choose `90 days` or `No expiration`
   - **Select scopes**: Check **`repo`** (this gives full control of private repositories)
4. Scroll down and click **"Generate token"**
5. **IMPORTANT**: Copy the token immediately! You won't be able to see it again.

### Step 2: Use the Token

When you run the push command and it asks for credentials:
- **Username**: `Dany-Koshy-P`
- **Password**: Paste your Personal Access Token (not your GitHub password!)

```bash
cd "/home/danykoshy/Videos/mulearn pec/game 1"
git push -u origin main
```

## Option 2: Use SSH (Alternative)

If you prefer SSH authentication:

### Generate SSH Key

```bash
ssh-keygen -t ed25519 -C "danykoshy10@gmail.com"
# Press Enter to accept default location
# Press Enter twice to skip passphrase (or set one if you prefer)
```

### Add SSH Key to GitHub

```bash
# Copy your public key
cat ~/.ssh/id_ed25519.pub
```

1. Go to **[github.com/settings/keys](https://github.com/settings/keys)**
2. Click **"New SSH key"**
3. Title: `My Linux Computer`
4. Paste the key from the `cat` command
5. Click **"Add SSH key"**

### Update Remote URL to SSH

```bash
cd "/home/danykoshy/Videos/mulearn pec/game 1"
git remote set-url origin git@github.com:Dany-Koshy-P/REPO-NAME.git
git push -u origin main
```

---

## Quick Fix (If you already created the repository)

**Make sure you replaced `REPO-NAME` with your actual repository name!**

For example, if your repo is called `cyber-quiz-game`:

```bash
cd "/home/danykoshy/Videos/mulearn pec/game 1"
git remote set-url origin https://github.com/Dany-Koshy-P/cyber-quiz-game.git
git push -u origin main
```

Then enter:
- Username: `Dany-Koshy-P`
- Password: Your **Personal Access Token** (from Step 1 above)

---

## Troubleshooting

**Error: "repository not found"**
- Make sure the repository exists on GitHub
- Check that the repository name in the URL is correct
- Verify the repository is under your account `Dany-Koshy-P`

**Error: "Invalid username or token"**
- Use your Personal Access Token, not your GitHub password
- Make sure you checked the `repo` scope when creating the token
- Try generating a new token if the old one expired
