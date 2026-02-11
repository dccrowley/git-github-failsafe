# Git & GitHub Quick Reference

## 🔴 Emergency Commands (Use When Things Break)

```bash
# CSS not loading?
rm -rf .next && npm run dev

# Node_modules too large?
git rm -r --cached node_modules/
git commit -m "Remove node_modules"

# Lost files?
git reflog
git reset --hard <commit-hash>

# Port conflict?
lsof -i :3000
kill -9 <PID>
```

## 🟢 Safe Push Workflow

```bash
# 1. Check everything
git status
git diff --cached

# 2. Add files (NOT everything)
git add src/ package.json tsconfig.json

# 3. Commit
git commit -m "feat: your message"

# 4. Verify branch
git branch

# 5. Push
git push origin branch-name
```

## 🟡 Problem Matrix

| Problem | Command |
|---------|---------|
| CSS 404 | `rm -rf .next && npm run dev` |
| Dev server stale | `npm run dev --force` |
| Port busy | `lsof -i :3000 && kill -9 <PID>` |
| Large file push | `git rm -r --cached file && git commit` |
| Missing config | Check file exists: `ls -la` |
| Git corrupted | `git fsck --lost-found` |
| Undo last commit | `git reset --soft HEAD~1` |
| Undo all changes | `git reset --hard HEAD` |

## 📋 Pre-Push Checklist

- [ ] `git status` shows only intended files
- [ ] `.gitignore` excludes `node_modules/`, `.next/`, etc.
- [ ] No files > 100MB
- [ ] `package.json` and `tsconfig.json` exist
- [ ] `npm run build` passes
- [ ] Correct branch: `git branch`
- [ ] Commit message is clear
- [ ] Ready to push to origin

## 🎯 Most Common Fixes

**For Next.js projects:**
```bash
# Clear cache and rebuild
rm -rf .next
npm run dev

# Verify CSS is loading
curl http://localhost:3000/_next/static/css/yourfile.css
```

**For Git issues:**
```bash
# Check what changed
git status
git diff

# Safe commit
git add src/
git commit -m "message"
git push origin branch
```

**For GitHub push issues:**
```bash
# Check large files
find . -size +50M -not -path "./node_modules/*"

# Ensure .gitignore works
git check-ignore node_modules/

# Push only source files
git add src/ package.json tsconfig.json
git commit -m "message"
git push origin branch
```
