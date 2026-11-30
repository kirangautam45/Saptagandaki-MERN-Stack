# Git Setup

Follow these steps the first time you use Git and GitHub. Do them once on each computer you use. They take about 15 minutes.

## 1. Install Git

| OS | How |
|---|---|
| Windows | Download Git from [git-scm.com](https://git-scm.com/download/win) and keep the default options. This also installs **Git Bash**. Run every command below in Git Bash |
| macOS | Open Terminal and run `git --version`. If Git isn't installed, macOS offers to install the Command Line Tools. Click **Install** |
| Linux (Ubuntu) | `sudo apt install git` |

Check that it works:

```bash
git --version
```

## 2. Create a GitHub account

Sign up at [github.com](https://github.com). Choose a professional username, because it will go on your CV.

## 3. Tell Git who you are

Git puts your name and email on every commit. Use the same email as your GitHub account, so your commits show up on your GitHub profile.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

```

The last line makes Git open VS Code when it needs you to write a message. On macOS, first open VS Code, press `Cmd+Shift+P`, and run **Shell Command: Install 'code' command in PATH**.

Line endings, so Windows and Mac users can work on the same code:

```bash
# Windows
git config --global core.autocrlf true

# macOS / Linux
git config --global core.autocrlf input
```

Check your settings:

```bash
git config --global --list
```

## 4. Connect to GitHub with an SSH key

An SSH key lets you push to GitHub without typing a password every time.

Create the key, and press Enter at each prompt to accept the defaults:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Copy the public key:

| OS | Command |
|---|---|
| Windows (Git Bash) | `clip < ~/.ssh/id_ed25519.pub` |
| macOS | `pbcopy < ~/.ssh/id_ed25519.pub` |
| Linux | `cat ~/.ssh/id_ed25519.pub`, then copy what it prints |

Add the key to GitHub: click your profile photo → **Settings** → **SSH and GPG keys** → **New SSH key**. Give it a title like "My laptop", paste the key, and click **Add SSH key**.

Test the connection, and type `yes` if it asks about the host:

```bash
ssh -T git@github.com
```

You should see `Hi <username>! You've successfully authenticated...`

> Only ever share the `.pub` file. The file without `.pub` is your private key.
> On a shared lab computer, set a passphrase when you create the key, or delete the key from GitHub at the end of the semester.

## 5. Get the course code

```bash
git clone https://github.com/kirangautam45/Saptagandaki-MERN-Stack.git
cd Saptagandaki-MERN-Stack
```

Run `git pull` inside that folder before each class to get the new code. Don't edit files in it. Do your own work in your own repo (step 6).

## 6. Put your own project on GitHub

Do this for each lab and for your final project.

Create the project and start a Git repo in it:

```bash
mkdir my-app
cd my-app
npm init -y
git init
```

Add a `.gitignore` **before** your first commit. It keeps `node_modules` and the passwords in `.env` off GitHub:

```bash
printf "node_modules/\n.env\n" > .gitignore
```

Make the first commit:

```bash
git add .
git commit -m "Initial commit"
```

On GitHub, click **+** → **New repository**. Name it `my-app`, leave README, .gitignore, and license turned off, and click **Create repository**. An empty repo avoids a conflict on your first push.

Connect your folder to it and push:

```bash
git remote add origin git@github.com:<your-username>/my-app.git
git push -u origin main
```

Refresh the GitHub page, and your code is there. After this, a plain `git push` is enough.

## 7. Everyday commands

| Command | What it does |
|---|---|
| `git status` | Shows what changed. Run it often |
| `git add .` | Stages all your changes for the next commit |
| `git commit -m "Add delete note route"` | Saves a snapshot with a message |
| `git push` | Sends your commits to GitHub |
| `git pull` | Gets new commits from GitHub |
| `git log --oneline` | Lists past commits |
| `git diff` | Shows changes you haven't staged yet |

In each class: `git pull` at the start, then code, then `git add .`, `git commit`, and `git push` each time something works. Your Git history counts toward your grade, so commit often.

Write commit messages that say what changed, like `Add login route` or `Fix 404 on missing note`. Avoid messages like `update` or `changes`.

## Common problems

| Error | Fix |
|---|---|
| `Author identity unknown` | Do step 3 |
| `Permission denied (publickey)` | Your SSH key isn't on GitHub. Redo step 4, then check with `ssh -T git@github.com` |
| `remote origin already exists` | `git remote set-url origin git@github.com:<your-username>/my-app.git` |
| `src refspec main does not match any` | You have no commits yet, or your branch is called `master`. Commit first, or run `git branch -M main` |
| `Updates were rejected because the remote contains work...` | Run `git pull`, then `git push` again |
| `refusing to merge unrelated histories` | You created the GitHub repo with a README. Run `git pull origin main --allow-unrelated-histories`, then `git push` |
| `node_modules` is on GitHub | Add `node_modules/` to `.gitignore`, then run `git rm -r --cached node_modules` and commit |
| You pushed `.env` with a password | Change that password right away (for example your MongoDB Atlas user). Deleting the file doesn't remove it from history. Then add `.env` to `.gitignore`, run `git rm --cached .env`, and commit |
| A strange editor opened after `git commit` | That's Vim. Type `:wq` and press Enter. Then set VS Code as your editor (step 3) |
