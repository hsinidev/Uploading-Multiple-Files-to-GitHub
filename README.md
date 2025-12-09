# 📤 Uploading Multiple Files to GitHub: A Troubleshooting Guide

<div align="center">

**🌐 Website:** [doodax.com](https://doodax.com) | **📧 Email:** [hsini.web@gmail.com](mailto:hsini.web@gmail.com)

</div>

> [!NOTE]
> **Context:** When uploading a large number of files (over 100) to GitHub, you cannot use the standard web interface. You must use Git from your command line interface (CLI).

This guide documents the standard process we followed and every common error encountered along the way, with step-by-step resolutions.

---

## 🏁 The Standard Upload Process (The "Happy Path")

This is the goal we were working towards. Follow these steps to upload your project.

### Prerequisites
- [x] Install **Git** on your computer.
- [x] Have an **empty repository** created on GitHub.com.

### Commands

1. **Navigate to your project folder**
   ```bash
   cd path/to/your/project
   ```

2. **Initialize the local directory**
   ```bash
   git init
   ```

3. **Stage all files for commit**
   ```bash
   git add .
   ```

4. **Commit the changes locally**
   ```bash
   git commit -m "Initial commit of all workflows"
   ```

5. **Connect your local repository**
   Replace `github.com` with your actual repository URL.
   ```bash
   git remote add origin https://github.com/USERNAME/REPO_NAME.git
   ```

6. **Set the main branch name**
   ```bash
   git branch -M main
   ```

7. **Push the files to GitHub**
   ```bash
   git push -u origin main
   ```

---

## 🔧 Troubleshooting Common Errors

Here are the specific errors we faced and how they were resolved.

### Problem 1: LF vs. CRLF Warnings

> **Error Message:**
> `warning: in the working copy of '...', LF will be replaced by CRLF the next time Git touches it`

**Explanation:**
This is a standard Windows warning. Windows uses `CRLF` for line breaks, while Git and Linux use `LF`. Git is just letting you know it will automatically manage this difference.

**Resolution:**
✅ **Ignore this warning.** The `git add .` command still worked correctly.

---

### Problem 2: `error: src refspec main does not match any`

> **Error Message:**
> ```text
> D:\n8n\n8n-collection>git push -u origin main
> error: src refspec main does not match any
> error: failed to push some refs to '...'
> ```

**Explanation:**
This usually happens if you try to push before you have successfully run the `git commit` command, or if your local branch name isn't clearly defined.

**Resolution:**
1. Ensure you have run the commit command:
   ```bash
   git commit -m "Your message"
   ```
2. Explicitly set the branch name using the `-M` flag:
   ```bash
   git branch -M main
   ```

---

### Problem 3: `fatal: unable to auto-detect email address`

> **Error Message:**
> ```text
> Author identity unknown
> *** Please tell me who you are.
> ...
> fatal: unable to auto-detect email address (got 'hsini@pro.(none)')
> ```

**Explanation:**
Git needs to know who is making the commit for auditing purposes before it can save the commit history.

**Resolution:**
Configure your local Git client with your email and name (use your own GitHub email):

```bash
git config --global user.email "hsini.moahmed@gmail.com"
git config --global user.name "hsinidev"

# Then re-run the commit command
git commit -m "Initial commit..."
```

---

### Problem 4: Remote contains work you do not have locally

> **Error Message:**
> ```text
> ! [rejected] main -> main (fetch first)
> hint: Updates were rejected because the remote contains work that you do not have locally.
> ```

**Explanation:**
You likely created a `README.md` file on GitHub's website when you made the repository, but that file doesn't exist in your local commit history yet. Git won't let you overwrite remote files without merging the histories first.

**Resolution:**
Pull the remote changes into your local repository using the `--allow-unrelated-histories` flag, and then push:

```bash
git pull origin main --allow-unrelated-histories

# Then push again
git push -u origin main
```

---

### Problem 5: `CONFLICT (add/add): Merge conflict in README.md`

> **Error Message:**
> ```text
> Auto-merging README.md
> CONFLICT (add/add): Merge conflict in README.md
> Automatic merge failed; fix conflicts and then commit the result.
> ```

**Explanation:**
This happened right after the `git pull` in Problem 4 because both your local commit and the remote GitHub commit added content to the exact same files (`README.md`, `Caddyfile`, etc.).

**Resolution:**
We resolved this by using the standard Git workflow:

1. Manually accept the merged files (by running `git add`).
2. Commit the merge result.
   ```bash
   git add .
   git commit -m "Merge remote changes and resolve conflicts"
   ```
3. Then push the resulting merged history.
   *(Note: This led immediately into Problem 6).*

---

### Problem 6: Push cannot contain secrets (GitHub Push Protection)

> **Error Message:**
> ```text
> remote: error: GH013: Repository rule violations found for refs/heads/main.
> remote:   —————————————————————————————————————————
> remote:     - Push cannot contain secrets
> ...
> remote:       —— Apify API Token ———————————————————————————————————
> ```

**Explanation:**
GitHub's security system scanned your workflow files and found live API keys in the code you were trying to push. It blocked the push to prevent a security breach.

**Resolution:**
> [!WARNING]
> Only do this if the keys are okay to expose publicly in a public workflow collection, or if you plan to rotate them immediately.

1. Navigate to the specific URL provided in the terminal output (`github.com...`).
2. Select a bypass reason (e.g., "I'll fix it later" or "The secret poses no risk").
3. After bypassing all detected secrets, run the push command one final time:
   ```bash
   git push -u origin main
   ```
