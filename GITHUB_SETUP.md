# GitHub Repository Setup Instructions

## Repository Name
Your repository will be named: **sql-injection-lab**
(Using hyphens instead of spaces for GitHub compatibility)

## Git Configuration

You need to configure your git user information before committing:

```powershell
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

Or set it globally for all repositories:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Steps to Push to GitHub

### 1. Configure Git (if not done)
```powershell
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### 2. Create Initial Commit
```powershell
git add .
git commit -m "Initial commit: SQL Injection Lab CTF project with penetration testing report"
```

### 3. Create Repository on GitHub
1. Go to https://github.com/new
2. Repository name: `sql-injection-lab`
3. Description: "CTF Lab - SQL Injection and Web Security Vulnerabilities"
4. Choose Public or Private
5. **Do NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

### 4. Connect and Push
After creating the repository, GitHub will show you commands. Use these:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/sql-injection-lab.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Alternative: Using GitHub CLI

If you have GitHub CLI installed:

```powershell
gh repo create sql-injection-lab --public --source=. --remote=origin --push
```

