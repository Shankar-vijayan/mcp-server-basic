# GitHub Repository Setup Guide

This guide will walk you through creating a GitHub repository and pushing your MCP server project to it.

## Step 1: Create Repository on GitHub

### Option A: Using GitHub Website (Recommended)

1. **Go to GitHub:**
   - Open your browser and go to [github.com](https://github.com)
   - Sign in to your GitHub account

2. **Create New Repository:**
   - Click the **"+"** icon in the top right corner
   - Select **"New repository"**

3. **Repository Settings:**
   - **Repository name:** `mcp-server-basic` (or your preferred name)
   - **Description:** "MCP Server for weather alerts using National Weather Service API"
   - **Visibility:** Choose **Public** or **Private**
   - **DO NOT** check "Initialize with README" (we already have one)
   - **DO NOT** add .gitignore or license (we already have them)
   - Click **"Create repository"**

4. **Copy the Repository URL:**
   - After creating, GitHub will show you commands
   - Copy the repository URL (it will look like):
     - HTTPS: `https://github.com/YOUR_USERNAME/mcp-server-basic.git`
     - SSH: `git@github.com:YOUR_USERNAME/mcp-server-basic.git`

## Step 2: Prepare Your Local Repository

### Check Current Status

Open PowerShell or Command Prompt in your project directory:

```bash
cd E:\Langchain\mcp_server\mcp-server-basic
git status
```

### Add All Files to Git

```bash
# Add all files to staging
git add .

# Check what will be committed
git status
```

### Make Your First Commit

```bash
# Create initial commit
git commit -m "Initial commit: MCP weather server with get_alerts tool"
```

## Step 3: Connect to GitHub and Push

### Add GitHub Remote

Replace `YOUR_USERNAME` with your actual GitHub username:

```bash
# Add remote repository (use HTTPS URL)
git remote add origin https://github.com/YOUR_USERNAME/mcp-server-basic.git

# Verify remote was added
git remote -v
```

### Push to GitHub

```bash
# Push to GitHub (first time)
git push -u origin master
```

**Note:** If you're using `main` as default branch:
```bash
# Rename branch to main if needed
git branch -M main
git push -u origin main
```

## Step 4: Authentication

If prompted for authentication:

### Option 1: Personal Access Token (Recommended for HTTPS)

1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` permissions
3. Use token as password when pushing

### Option 2: GitHub CLI

```bash
# Install GitHub CLI if not installed
# Then authenticate
gh auth login
```

### Option 3: SSH (Alternative)

If you prefer SSH:

1. Generate SSH key (if you don't have one):
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```

2. Add SSH key to GitHub:
   - Copy public key: `cat ~/.ssh/id_ed25519.pub`
   - GitHub → Settings → SSH and GPG keys → New SSH key

3. Use SSH URL instead:
   ```bash
   git remote set-url origin git@github.com:YOUR_USERNAME/mcp-server-basic.git
   ```

## Step 5: Verify

1. **Check GitHub:**
   - Go to your repository on GitHub
   - You should see all your files there

2. **Verify locally:**
   ```bash
   git log
   git remote -v
   ```

## Complete Command Sequence

Here's the complete sequence of commands to run:

```powershell
# Navigate to project directory
cd E:\Langchain\mcp_server\mcp-server-basic

# Check status
git status

# Add all files
git add .

# Commit
git commit -m "Initial commit: MCP weather server"

# Add remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/mcp-server-basic.git

# Push to GitHub
git push -u origin master
```

## Troubleshooting

### Issue: "fatal: remote origin already exists"

**Solution:**
```bash
# Remove existing remote
git remote remove origin

# Add correct remote
git remote add origin https://github.com/YOUR_USERNAME/mcp-server-basic.git
```

### Issue: "Permission denied" or authentication errors

**Solutions:**
1. Use Personal Access Token instead of password
2. Or switch to SSH authentication
3. Or use GitHub CLI: `gh auth login`

### Issue: "Updates were rejected because the remote contains work"

**Solution:**
```bash
# Pull and merge remote changes first
git pull origin master --allow-unrelated-histories

# Then push
git push -u origin master
```

### Issue: Branch name mismatch (master vs main)

**Solution:**
```bash
# Rename local branch to main
git branch -M main

# Push to main
git push -u origin main
```

## Future Updates

After initial setup, to push future changes:

```bash
# Add changed files
git add .

# Commit changes
git commit -m "Your commit message describing changes"

# Push to GitHub
git push
```

## Adding a License

If you want to add a license file:

```bash
# Create LICENSE file (choose appropriate license)
# Then add it
git add LICENSE
git commit -m "Add LICENSE file"
git push
```

## Creating Releases

1. Go to your GitHub repository
2. Click "Releases" → "Create a new release"
3. Tag version: `v1.0.0`
4. Release title: "Initial Release"
5. Add release notes
6. Click "Publish release"

---

**You're all set!** Your MCP server project is now on GitHub and ready to share.

