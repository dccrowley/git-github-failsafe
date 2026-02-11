# Git & GitHub Failsafe Plugin

A comprehensive troubleshooting and recovery skill for Git and GitHub-related issues, CSS loading problems, configuration errors, and common development blockers.

## 📚 Contents

- **SKILL.md** - Main skill definition with detailed solutions for 10+ common issues
- **QUICK_REFERENCE.md** - Fast lookup commands and problem matrix
- **TROUBLESHOOTING_TREE.md** - Decision tree for diagnosing your problem
- **plugin.json** - Plugin manifest for Claude Code

## 🚀 How to Use

### Method 1: Mention the Skill
When you encounter a Git/GitHub issue, you can say:
```
"I'm getting CSS 404 errors, can you use the git-github-failsafe skill?"
```

### Method 2: Describe Your Problem
Simply describe what's happening, and if it matches the skill triggers, it will activate automatically:
```
"CSS is not loading anymore"
"I can't push to GitHub, file too large error"
"Dev server won't start, port in use"
"Configuration files are missing"
```

### Method 3: Direct Command Reference
The skill files provide command references you can use directly:
- Emergency fixes in QUICK_REFERENCE.md
- Step-by-step decision tree in TROUBLESHOOTING_TREE.md
- Detailed explanations in SKILL.md

## 📋 What This Skill Covers

✅ **CSS/JS Loading Issues**
- 404 errors on CSS files
- Stale/cached content not updating
- Module import failures

✅ **GitHub Push Problems**
- Large file size errors (node_modules)
- Rejected pushes
- Configuration file issues

✅ **Dev Server Issues**
- Port already in use
- Cache not clearing
- Server won't start

✅ **Git Management**
- Branch confusion
- Accidentally deleted files
- Bad commits
- Merge conflicts

✅ **Configuration Problems**
- Missing package.json
- Missing tsconfig.json
- .gitignore not working

✅ **Emergency Recovery**
- Restore deleted files
- Undo commits safely
- Fix corrupted git repos

## 🎯 Quick Start Examples

### "CSS not loading"
Go to QUICK_REFERENCE.md → Emergency Commands → CSS not loading:
```bash
rm -rf .next && npm run dev
```

### "Can't push, file too large"
See SKILL.md → Section 2 → Large node_modules Blocking GitHub Push

### "Lost a file I committed"
Use TROUBLESHOOTING_TREE.md → Git History section, then follow the recovery steps

## 📁 Installation Location

```
/Users/d.crowley/.claude/plugins/user-plugins/git-github-failsafe/
├── plugin.json
├── README.md
└── skills/
    └── git-github-failsafe/
        ├── SKILL.md
        ├── QUICK_REFERENCE.md
        └── TROUBLESHOOTING_TREE.md
```

Claude Code will automatically detect this plugin in the user-plugins directory.

## 🔧 Skill Triggers

This skill activates when you mention:
- "git help", "github fix", "git issue"
- "push to github", "reset git"
- "fix git problems", "git emergency"
- "github failsafe"
- CSS/JS loading issues
- Port conflicts, cache problems
- Missing config files
- Large file push errors
- Branch conflicts

## 📖 Reading Guide

1. **First time using this?** → Read TROUBLESHOOTING_TREE.md
2. **Need a quick command?** → See QUICK_REFERENCE.md
3. **Want detailed explanation?** → Read SKILL.md section for your issue
4. **Emergency situation?** → Jump to "Emergency Commands" in QUICK_REFERENCE.md

## ⚠️ Safety Levels

Commands are marked as:
- 🟢 **Safe** - Always safe to run
- 🟡 **Careful** - Read what it does first
- 🔴 **Dangerous** - Only if you know what you're doing

See TROUBLESHOOTING_TREE.md for the full safety guide.

## 💡 Common Issues & Their Location

| Issue | Location |
|-------|----------|
| CSS 404 errors | SKILL.md #1 or QUICK_REFERENCE.md |
| Can't push to GitHub | SKILL.md #2 |
| Missing config files | SKILL.md #3 |
| Dev server issues | SKILL.md #4 |
| Layout problems | SKILL.md #5 |
| Git branch issues | SKILL.md #6 |
| Port in use | SKILL.md #7 |
| String escaping errors | SKILL.md #8 |
| Module import failures | SKILL.md #9 |
| Lost files | SKILL.md #10 |

## 🆘 Still Stuck?

1. Check TROUBLESHOOTING_TREE.md for your exact symptom
2. Look at "Examples: Real Scenarios" section
3. Verify error message matches one of the 10 main issues
4. Follow the provided command sequence exactly
5. Check browser console and network tab for additional clues

## 🔄 Version History

**v1.0.0** (2026-02-11)
- Initial release
- 10 comprehensive solutions
- Quick reference guide
- Troubleshooting decision tree
- 40+ command examples

## 📝 Notes

This skill was created based on actual issues encountered during the Lesson Asset Hub development project, including:
- Multiple CSS loading failures and dev server cache issues
- GitHub push blocking due to large node_modules
- Missing configuration files (package.json, tsconfig.json)
- Layout and alignment problems
- Various Git workflow issues

All solutions have been tested and verified to work.
