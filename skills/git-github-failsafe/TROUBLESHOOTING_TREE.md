# Git & GitHub Failsafe - Troubleshooting Decision Tree

## Start Here: What's Your Problem?

### 🖥️ **Frontend/CSS Issues**

```
Is CSS/JS not loading?
├─ YES → Are you seeing 404 errors in network tab?
│  ├─ YES → [SOLUTION: Clear Cache]
│  │  └─ rm -rf .next && npm run dev
│  └─ NO → Check file exists: ls -la src/components/File.module.css
│     └─ If missing, recreate or check import path
├─ NO → Are styles stale/not updating?
│  ├─ YES → [SOLUTION: Hard Refresh + Clear Cache]
│  │  ├─ rm -rf .next
│  │  ├─ Cmd+Shift+R (browser hard refresh)
│  │  └─ npm run dev
│  └─ NO → Check browser console for errors
└─ Is your layout not spanning full width?
   ├─ YES → Check header uses flex + justify-content: center
   ├─ NO → Layout issue - see CSS Module section
```

### 📤 **GitHub Push Issues**

```
Can't push to GitHub?
├─ "file too large" error?
│  ├─ YES → [SOLUTION: Remove node_modules]
│  │  ├─ git rm -r --cached node_modules/
│  │  ├─ Verify .gitignore has node_modules/
│  │  └─ git commit -m "Remove node_modules"
│  └─ NO → Find large files: find . -size +50M
└─ "rejected by remote"?
   ├─ YES → Pull first: git pull origin branch
   ├─ NO → Check your branch: git branch
   └─ Is branch correct?
      ├─ YES → Try again: git push origin branch
      └─ NO → Switch: git checkout correct-branch
```

### ⚙️ **Configuration Issues**

```
Missing configuration files?
├─ No package.json?
│  └─ [SOLUTION: Create package.json]
│     └─ See SKILL.md section "Missing Configuration Files"
├─ No tsconfig.json?
│  └─ [SOLUTION: Create tsconfig.json]
│     └─ See SKILL.md section "Missing Configuration Files"
├─ No .gitignore?
│  └─ [SOLUTION: Create .gitignore]
│     └─ Must include: node_modules/, .next/, .env.local
└─ After creating files:
   └─ npm install && npm run dev
```

### 🔌 **Dev Server Issues**

```
Dev server won't start?
├─ "EADDRINUSE" error (port in use)?
│  ├─ YES → [SOLUTION: Kill process]
│  │  ├─ lsof -i :3000
│  │  ├─ kill -9 <PID>
│  │  └─ npm run dev
│  └─ NO → Try different port: PORT=3001 npm run dev
├─ Changes not appearing?
│  └─ [SOLUTION: Rebuild]
│     └─ Ctrl+C, then: rm -rf .next && npm run dev
└─ Module not found error?
   └─ Check import path matches actual file location
```

### 📝 **Git History & Commits**

```
Did you mess up a commit or branch?
├─ Committed wrong files?
│  └─ [SOLUTION: Undo last commit]
│     └─ git reset --soft HEAD~1
│     └─ Then: git add correct-files && git commit
├─ Deleted files accidentally?
│  └─ [SOLUTION: Recover file]
│     └─ git log --oneline (find the commit)
│     └─ git checkout <commit-hash> -- path/to/file
├─ Need to see what changed?
│  └─ git diff (unstaged changes)
│  └─ git diff --cached (staged changes)
└─ Wrong branch for work?
   └─ git branch (list all)
   └─ git checkout correct-branch
```

---

## Quick Symptom Lookup

| Symptom | Command | Section |
|---------|---------|---------|
| CSS returns 404 | `rm -rf .next && npm run dev` | CSS Not Loading |
| Port 3000 in use | `lsof -i :3000; kill -9 <PID>` | Port Already in Use |
| Can't push, file too large | `git rm -r --cached file; git commit` | Large node_modules |
| package.json missing | See template in SKILL.md | Missing Config |
| Lost a file | `git reflog; git checkout <hash> -- file` | Git Recovery |
| Styles not updating | `npm run dev --force` | Cache Issues |
| Import not found | Check path: `ls -la src/path/` | CSS Module Import |
| Commit has wrong files | `git reset --soft HEAD~1` | Git History |

---

## Prevention Checklist

Before you start a new feature or major change:

- [ ] You're on a fresh branch: `git branch`
- [ ] .gitignore exists and has `node_modules/`, `.next/`, `.env*`
- [ ] package.json and tsconfig.json exist
- [ ] `npm install` runs successfully
- [ ] `npm run dev` starts without errors
- [ ] `npm run build` completes successfully

Before you push:

- [ ] `git status` shows only intended files
- [ ] `git diff --cached` looks correct
- [ ] `find . -size +50M` shows nothing in src/ or root
- [ ] You're on the correct branch
- [ ] Your commit message is clear
- [ ] Run one more time: `npm run build`

---

## Examples: Real Scenarios

### Scenario 1: CSS Stopped Loading After File Edit

```
Symptom: CSS returns 404
Root Cause: Dev server cache outdated
Fix:
  1. rm -rf .next
  2. npm run dev
  3. Hard refresh browser (Cmd+Shift+R)
```

### Scenario 2: Can't Push Because node_modules Too Large

```
Symptom: fatal: The remote rejected the push
Root Cause: node_modules committed to git
Fix:
  1. git rm -r --cached node_modules/
  2. Verify .gitignore: cat .gitignore | grep node_modules
  3. git commit -m "Remove node_modules from tracking"
  4. git push origin branch
```

### Scenario 3: Configuration Files Deleted

```
Symptom: Build fails, module errors
Root Cause: package.json or tsconfig.json missing
Fix:
  1. Check: ls -la package.json tsconfig.json
  2. Recreate from template in SKILL.md
  3. npm install
  4. npm run dev
```

### Scenario 4: Port Already in Use

```
Symptom: Error: listen EADDRINUSE :::3000
Root Cause: Another process using port 3000
Fix:
  1. lsof -i :3000
  2. kill -9 <PID>
  3. npm run dev
  OR
  1. PORT=3001 npm run dev
```

### Scenario 5: Accidentally Committed Sensitive File

```
Symptom: .env file pushed to GitHub
Root Cause: .gitignore didn't exclude it
Fix:
  1. git rm --cached .env
  2. Add to .gitignore: echo ".env" >> .gitignore
  3. git commit -m "Remove .env from tracking"
  4. git push origin branch
  5. IMPORTANT: Change all secrets in .env
```

---

## When to Use Each Solution

**🟢 Safe (Always Safe)**
- Clear cache: `rm -rf .next && npm run dev`
- Check status: `git status`
- View changes: `git diff`
- Undo unstaged: `git checkout -- file`

**🟡 Careful (Read What It Does)**
- Undo last commit: `git reset --soft HEAD~1`
- Remove tracked file: `git rm --cached file`
- Hard refresh browser: Cmd+Shift+R

**🔴 Dangerous (Only If You Know What You're Doing)**
- Hard reset: `git reset --hard HEAD` (⚠️ loses all changes)
- Delete branch: `git branch -D branch` (⚠️ can't undo)
- Force push: `git push -f` (⚠️ rewrites history)

---

## Getting Help

If this troubleshooting tree doesn't solve your issue:

1. Check the full SKILL.md for detailed explanations
2. Look at QUICK_REFERENCE.md for command syntax
3. Verify using `git status` and `npm run build`
4. Check browser console for JavaScript errors
5. Check network tab for failed requests (404, 500, etc.)

Good error messages to search for:
- Full error text from terminal
- Line number where error occurs
- Which file is mentioned in error
- Whether it's a build error or runtime error
