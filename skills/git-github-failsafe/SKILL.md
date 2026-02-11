---
name: git-github-failsafe
description: This skill should be used when the user asks to "git help", "github fix", "git issue", "push to github", "reset git", "fix git problems", "git emergency", "github failsafe", or when encountering git/GitHub errors like 404s, large file issues, cache problems, missing configs, or branch conflicts. Use this when CSS is not loading, node_modules is too large, config files are missing, or git operations are failing.
version: 1.0.0
license: MIT
---

# Git & GitHub Failsafe Skill

A comprehensive troubleshooting and recovery guide for common Git and GitHub issues encountered during development workflows.

## Overview

This skill provides systematic debugging and recovery procedures for Git and GitHub-related problems, including CSS loading issues, file size limits, configuration problems, cache issues, and push/pull failures.

## Common Issues & Solutions

### 1. CSS Not Loading (404 Errors)

**Symptoms:**
- CSS files returning 404 errors
- Styles not applying after changes
- `GET /path/to/file.css 404` in console/network tab

**Solutions (in order):**

```bash
# For Next.js projects:
rm -rf .next
npm run dev

# Verify CSS file exists:
ls -la src/styles/
ls -la src/components/

# Check if CSS file is actually there:
curl http://localhost:3000/_next/static/css/your-file.css

# For other frameworks, clear cache:
rm -rf build/
rm -rf dist/
npm run dev
```

**Root Causes:**
- Dev server cache not cleared
- CSS Module not properly imported
- File path incorrect in import statement
- Dev server not restarted after file changes

---

### 2. Large node_modules Blocking GitHub Push

**Symptoms:**
- `fatal: The remote rejected the push`
- `file too large` error
- Large binary files in node_modules exceeding GitHub's 100MB limit

**Solutions:**

```bash
# Check what's causing the issue:
du -sh node_modules/
find node_modules -size +50M

# Ensure .gitignore exists with node_modules:
cat > .gitignore << 'EOF'
node_modules/
.next/
build/
out/
dist/
.env.local
.env.*.local
.DS_Store
*.pem
EOF

# If already committed, remove from git history:
git rm -r --cached node_modules/
git commit -m "Remove node_modules from git tracking"

# Only commit source files:
git add package.json package-lock.json tsconfig.json src/
git commit -m "Add source files only"
git push origin branch-name
```

**Prevention:**
- Always add `node_modules/` to `.gitignore` BEFORE first commit
- Check `.gitignore` is committed with your code
- Verify with: `git check-ignore node_modules/`

---

### 3. Missing Configuration Files

**Symptoms:**
- Build errors: "Cannot find package.json"
- TypeScript errors without tsconfig.json
- Module resolution failures

**Solutions:**

```bash
# Recreate package.json for Next.js:
cat > package.json << 'EOF'
{
  "name": "project-name",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "14.2.35",
    "react": "^18",
    "react-dom": "^18"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/react": "^18",
    "@types/react-dom": "^18",
    "typescript": "^5"
  }
}
EOF

# Recreate tsconfig.json:
cat > tsconfig.json << 'EOF'
{
  "compilerOptions": {
    "target": "ES5",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "jsx": "preserve",
    "incremental": true,
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
EOF

# Reinstall dependencies:
npm install
```

---

### 4. Dev Server Cache Issues

**Symptoms:**
- Changes not appearing in browser
- CSS/JS not updating despite file modifications
- Stale content even after file save

**Solutions:**

```bash
# For Next.js:
rm -rf .next
npm run dev

# For React/Vite:
rm -rf node_modules/.vite
npm run dev

# Hard refresh browser:
# Chrome/Firefox: Ctrl+Shift+R (or Cmd+Shift+R on Mac)
# Safari: Cmd+Shift+R or Cmd+Option+E

# Check if port is in use and find alternative:
lsof -i :3000
# Kill process if needed:
kill -9 <PID>

# Try alternative port:
PORT=3001 npm run dev
```

---

### 5. Header/Layout Not Full Width

**Symptoms:**
- Header doesn't span full width of viewport
- Layout doesn't match design
- Centered content pushing header

**Solutions:**

For centered 62% layouts with full-width headers:

```css
/* Page/App container */
.app {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background-color: #f5f5f5;
}

/* Full-width header */
header {
  width: 100%;
  display: flex;
  justify-content: center;
  background-color: #f5f5f5;
  border-bottom: 1px solid #ddd;
}

/* Content inside header (62% centered) */
.headerContent {
  width: 62%;
  min-width: 768px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Container below header */
.container {
  width: 62%;
  min-width: 768px;
  margin: 0 auto;
}

/* Responsive fallback */
@media (max-width: 1024px) {
  .headerContent,
  .container {
    width: 100%;
  }
}
```

---

### 6. Git Branch Conflicts & Submodules

**Symptoms:**
- Can't push to submodule branch
- "No commits yet" error
- Trying to push web/ to main instead of web-frontend

**Solutions:**

```bash
# For git submodules, navigate to submodule directory:
cd web/
git status
git branch

# Create feature branch in submodule:
git checkout -b web-frontend
git add .
git commit -m "Feature: Update web component"

# Push from submodule:
git push origin web-frontend

# Or create new branch and set upstream:
git checkout -b feature/updates
git push -u origin feature/updates

# From parent repo, verify submodule pointer:
cd ..
git add web/
git commit -m "Update web submodule pointer"
git push origin main

# If submodule is out of sync:
git submodule update --remote web/
git add web/
git commit -m "Sync web submodule to latest"
```

---

### 7. Port Already in Use

**Symptoms:**
- `Error: listen EADDRINUSE :::3000`
- Can't start dev server
- Port conflict with another process

**Solutions:**

```bash
# Find what's using the port:
lsof -i :3000
# or
netstat -tulpn | grep :3000

# Kill the process:
kill -9 <PID>

# Or use a different port:
npm run dev -- -p 3001
PORT=3001 npm run dev

# Restart completely:
npm run dev --force
```

---

### 8. String Escaping and Template Errors

**Symptoms:**
- Template parsing errors with apostrophes
- SyntaxError in components
- JSX parsing failures

**Solutions:**

```tsx
// ❌ Bad - Single quotes around string with apostrophe
const text = "Newton's Laws Worksheet";

// ✅ Good - Use double quotes or escape apostrophe
const text = "Newton's Laws Worksheet"; // No escaping needed
const text = 'Newton\'s Laws Worksheet'; // Escaped
const text = `Newton's Laws Worksheet`; // Template literal

// For JSX attributes:
<div title="Newton's Laws Worksheet">...</div> // ✅ Good
<div title='Newton\'s Laws Worksheet'>...</div> // ✅ Good
```

---

### 9. CSS Module Import Issues

**Symptoms:**
- "Cannot find module './file.module.css'"
- Styles not applying to component
- Import path incorrect

**Solutions:**

```tsx
// Check file structure first:
// src/components/Header.tsx
// src/components/Header.module.css  ← Must exist

// Correct import:
import styles from './Header.module.css';

// Use in component:
<div className={styles.header}>
  <h1 className={styles.title}>Title</h1>
</div>

// Verify CSS file exists:
// Terminal: ls -la src/components/Header.module.css

// Check for typos in filenames
// Note: .module.css is required for CSS Modules
```

---

### 10. Git History & Reset Recovery

**Symptoms:**
- Accidentally deleted files with git reset
- Lost configuration files
- Want to recover previous commits

**Solutions:**

```bash
# View recent commits:
git log --oneline -10

# Recover a deleted file:
git checkout <commit-hash> -- path/to/file.js

# Recover from last commit:
git checkout HEAD -- src/

# Undo last commit (keep changes):
git reset --soft HEAD~1

# Undo last commit (discard changes):
git reset --hard HEAD~1

# View reflog to find lost commits:
git reflog

# Restore from reflog:
git reset --hard <reflog-entry>
```

---

## Pre-Push Checklist

Always run this before pushing to GitHub:

```bash
# 1. Check git status:
git status

# 2. Verify .gitignore is correct:
cat .gitignore | grep -E "node_modules|\.next|build|\.env"

# 3. Check for large files:
find . -size +50M -not -path "./.git/*" -not -path "./node_modules/*"

# 4. Verify all config files exist:
ls -la package.json tsconfig.json .gitignore

# 5. Stage appropriate files:
git add src/ package.json tsconfig.json .gitignore

# 6. Review changes:
git diff --cached

# 7. Commit:
git commit -m "feat: descriptive message"

# 8. Check branch is correct:
git branch

# 9. Push:
git push origin branch-name

# 10. Verify on GitHub:
# Visit github.com/username/repo/commits/branch-name
```

---

## Emergency Commands

When things go really wrong:

```bash
# Clean slate - removes untracked files:
git clean -fd

# Remove all uncommitted changes:
git reset --hard HEAD

# Check for corruption:
git fsck --lost-found

# Stash current work:
git stash
git stash list
git stash pop

# Start completely fresh (⚠️ careful):
rm -rf .git
git init
git add .
git commit -m "Initial commit"
git remote add origin <url>
git push -u origin main
```

---

## Prevention Tips

1. **Always commit .gitignore first** before any other files
2. **Check file sizes** before commits with `du -sh`
3. **Run builds locally** before pushing: `npm run build`
4. **Test dev server** after major changes
5. **Verify imports** match actual file paths
6. **Clear caches** when seeing stale content: `rm -rf .next && npm run dev`
7. **Use git hooks** to prevent bad commits (if set up)
8. **Branch early** for significant changes to avoid conflicts

---

## When to Use This Skill

Invoke this skill when you encounter:
- ✅ CSS/JS not loading or returning 404s
- ✅ Git push failures or file size errors
- ✅ Missing configuration files (package.json, tsconfig.json, .gitignore)
- ✅ Dev server cache issues or stale content
- ✅ Layout not rendering correctly
- ✅ Port already in use errors
- ✅ Git merge conflicts or branch issues
- ✅ String parsing or escaping errors in code
- ✅ Module import failures
- ✅ Accidentally deleted files in git

This skill provides systematic troubleshooting to get you back on track quickly.
