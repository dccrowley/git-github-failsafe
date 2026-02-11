# Git & GitHub Failsafe Skill 🔧

A comprehensive Claude Code skill plugin for troubleshooting and recovering from common Git, GitHub, CSS, and development workflow issues.

**Perfect for:** Next.js projects, Node.js development, GitHub workflows, and general development troubleshooting.

## 📌 Quick Links

- **Problems Solved:** 10 comprehensive categories with solutions
- **Documentation:** ~43KB with 1,814 lines of detailed guides
- **Command Examples:** 40+ tested and verified commands
- **Real Scenarios:** 5 real-world examples from production
- **Decision Trees:** Systematic diagnosis flowcharts

## 🚀 Quick Start

### Installation

**Option 1: For Claude Code Users**
```bash
# Clone into your Claude Code plugins directory
git clone https://github.com/dccrowley/git-github-failsafe.git ~/.claude/plugins/user-plugins/git-github-failsafe
```

**Option 2: Manual Installation**
1. Download this repository
2. Copy to: `~/.claude/plugins/user-plugins/git-github-failsafe/`
3. Restart Claude Code
4. The skill will be automatically available

### Usage

Just describe your problem in Claude Code:
```
"CSS is not loading and returning 404 errors"
```

The git-github-failsafe skill will automatically activate with solutions.

Or explicitly request it:
```
"Use the git-github-failsafe skill"
```

## 📚 What's Included

### Files

| File | Purpose | Size |
|------|---------|------|
| **SKILL.md** | 10 detailed problem solutions | 11K |
| **QUICK_REFERENCE.md** | Fast command lookup (most useful!) | 2.0K |
| **TROUBLESHOOTING_TREE.md** | Decision trees for diagnosis | 6.9K |
| **README.md** | How to use the skill | 4.8K |
| **INDEX.md** | Navigation guide | 6.0K |
| **FILE_MANIFEST.txt** | Complete file documentation | 5.0K |
| **INSTALLATION_SUMMARY.txt** | Installation details | 6.3K |
| **plugin.json** | Claude Code plugin manifest | 521B |

### Problems Solved

1. ✅ **CSS Not Loading (404 Errors)**
   - Dev server cache issues
   - CSS Module import failures
   - Quick fix: `rm -rf .next && npm run dev`

2. ✅ **Large node_modules Blocking GitHub Push**
   - File size limit issues (100MB+)
   - Git tracking problems
   - Solutions included for removal and prevention

3. ✅ **Missing Configuration Files**
   - Lost package.json, tsconfig.json
   - Build failures
   - Templates provided for recreation

4. ✅ **Dev Server Cache Issues**
   - Stale content not updating
   - Browser cache problems
   - Complete refresh procedures

5. ✅ **Header/Layout Not Full Width**
   - Layout not matching design specs
   - Responsive design issues
   - CSS fixes with flexbox solutions

6. ✅ **Git Branch Conflicts & Submodules**
   - Wrong branch for push
   - Submodule pointer issues
   - Proper branch workflow included

7. ✅ **Port Already in Use**
   - EADDRINUSE errors
   - Process conflicts
   - Find and kill process solutions

8. ✅ **String Escaping and Template Errors**
   - Apostrophe and quote issues
   - JSX parsing failures
   - Proper escaping patterns

9. ✅ **CSS Module Import Issues**
   - Cannot find module errors
   - Path verification
   - Correct import patterns

10. ✅ **Git History & Reset Recovery**
    - Accidentally deleted files
    - Bad commits
    - Reflog recovery methods

## 🎯 How to Use

### For Quick Fixes (5 minutes)
1. Open: `skills/git-github-failsafe/QUICK_REFERENCE.md`
2. Find your issue in the problem matrix
3. Run the suggested command

### For Diagnosis (15 minutes)
1. Open: `skills/git-github-failsafe/TROUBLESHOOTING_TREE.md`
2. Follow the decision tree for your issue
3. Get to the solution systematically

### For Understanding (30 minutes)
1. Open: `skills/git-github-failsafe/SKILL.md`
2. Find the section for your problem (1-10)
3. Read root causes and prevention tips

## 📖 Documentation

All documentation is in Markdown format for easy reading in any editor or viewer.

### Key Files to Bookmark

- **QUICK_REFERENCE.md** - Use this 95% of the time for fast lookups
- **TROUBLESHOOTING_TREE.md** - Use when diagnosing unknown issues
- **SKILL.md** - Use for detailed explanations and prevention

## 🔐 Safety Levels

Commands are marked by safety level:

🟢 **Always Safe** (No risk whatsoever)
- `git status`, `git diff`, `rm -rf .next`, `npm run dev`

🟡 **Careful** (Review before running)
- `git reset --soft HEAD~1`, `git rm --cached file`

🔴 **Dangerous** (Only if you know what you're doing)
- `git reset --hard HEAD`, `git push -f`, `git branch -D`

See TROUBLESHOOTING_TREE.md for the complete safety guide.

## 📊 Statistics

- **Total Files:** 8
- **Total Size:** ~43KB
- **Total Lines:** 1,814
- **Problem Categories:** 10
- **Command Examples:** 40+
- **Real-World Scenarios:** 5
- **Decision Trees:** 5
- **Tables/Matrices:** 6
- **Code Templates:** 5

## 🛠️ Built From Real Experience

This skill was created based on actual issues encountered during the development of the **Lesson Asset Hub** project, including:

- Multiple CSS loading failures and dev server cache issues
- GitHub push blocking due to large node_modules
- Missing configuration files (package.json, tsconfig.json)
- Layout and alignment problems
- Various Git workflow issues

All solutions have been tested and verified to work in real scenarios.

## 🚀 Activation Triggers

The skill automatically activates when you mention:

- "CSS not loading", "404 error"
- "Can't push to GitHub"
- "Dev server issue", "port in use"
- "Missing config files"
- "Git problem", "git emergency"
- "git-github-failsafe"
- Any of the 10 problem categories

## 💡 Examples

### Example 1: CSS Not Loading
```
You: "CSS files are returning 404 errors"
Skill activates with: rm -rf .next && npm run dev
```

### Example 2: GitHub Push Issues
```
You: "I can't push, file too large error"
Skill activates with: git rm -r --cached node_modules/
```

### Example 3: Dev Server Problems
```
You: "Port 3000 already in use"
Skill activates with: lsof -i :3000 && kill -9 <PID>
```

## 📦 Requirements

- Claude Code (with skill plugin support)
- Any development project using Git and GitHub
- Preferably Node.js/Next.js projects

## 🤝 Contributing

This skill is designed to be comprehensive but also maintainable. If you:
- Find issues not covered
- Have better solutions for something
- Want to add new problem categories
- Find unclear documentation

Feel free to open an issue or submit improvements!

## 📝 License

This skill is provided as-is for use with Claude Code.

## 🎉 Features

✨ **Comprehensive:** 10 problem categories with solutions
✨ **Accessible:** Multiple documentation formats for different needs
✨ **Practical:** 40+ real command examples
✨ **Safe:** Safety level markings on all commands
✨ **Educational:** Root cause explanations and prevention tips
✨ **Tested:** Built from real production issues
✨ **Well-Documented:** 1,814 lines of clear, organized guides
✨ **Easy Installation:** Works as a Claude Code plugin

## 🆘 Troubleshooting

### Skill Not Activating?
1. Verify installation location: `~/.claude/plugins/user-plugins/git-github-failsafe/`
2. Check plugin.json exists and is valid
3. Restart Claude Code
4. Try explicitly: "Use the git-github-failsafe skill"

### Need Help with a Specific Issue?
1. Check INDEX.md for quick navigation
2. Use QUICK_REFERENCE.md for fast lookup
3. Follow TROUBLESHOOTING_TREE.md for diagnosis
4. Read SKILL.md section for detailed explanation

## 📞 Support

For issues specific to the skill, check:
- FILE_MANIFEST.txt - What's in each file
- INSTALLATION_SUMMARY.txt - Installation details
- README.md - Basic usage guide

## 🔄 Version History

**v1.0.0** (2026-02-11)
- Initial release
- 10 comprehensive problem solutions
- Quick reference guide
- Troubleshooting decision trees
- Full documentation suite

---

**Ready to troubleshoot?** Just describe your problem and let the git-github-failsafe skill help! 🚀
