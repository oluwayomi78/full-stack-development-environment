
---

### 3️⃣ **git-setup.md**

```markdown
# Git & GitHub Setup

Git is a version control system that tracks your changes. GitHub stores your projects online.

## Install Git

```bash
sudo apt install git
git --version

Configure Git

git config --global user.name "Precious"
git config --global user.email "your-email@example.com"
git config --list

Basic Git Commands

Initialize repository: git init

Add files: git add .

Commit changes: git commit -m "Initial commit"

Create repository on GitHub and connect:

git remote add origin https://github.com/oluwayomi78/fullstack-environment-setup.git
git push -u origin main