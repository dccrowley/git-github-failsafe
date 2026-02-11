# Git & GitHub Failsafe Skill - Complete Index

## 📍 You Are Here

This skill is now installed and ready to use in Claude Code.

**Plugin Location:** `/Users/d.crowley/.claude/plugins/user-plugins/git-github-failsafe/`

---

## 📚 Available Files & What They Do

### 🎯 START HERE

1. **README.md** (4.8K)
   - Overview and how to use the skill
   - What's covered and quick start examples
   - Installation confirmation
   - **Read this first** if this is your first time

2. **TROUBLESHOOTING_TREE.md** (6.9K)
   - Decision tree for diagnosing your issue
   - Symptom lookup table
   - Real-world scenario examples
   - Safety level guide
   - **Use this** when something is broken

### 🚀 QUICK ACCESS

3. **QUICK_REFERENCE.md** (2.0K)
   - Emergency commands you can run now
   - Problem matrix table
   - Pre-push checklist
   - Most common fixes
   - **Use this** when you need a fast answer

### 📖 DETAILED SOLUTIONS

4. **SKILL.md** (11K)
   - 10 comprehensive problem categories:
     1. CSS Not Loading (404 Errors)
     2. Large node_modules Blocking GitHub Push
     3. Missing Configuration Files
     4. Dev Server Cache Issues
     5. Header/Layout Not Full Width
     6. Git Branch Conflicts & Submodules
     7. Port Already in Use
     8. String Escaping and Template Errors
     9. CSS Module Import Issues
     10. Git History & Reset Recovery
   - Pre-push checklist
   - Emergency commands
   - Prevention tips
   - **Use this** for detailed explanations

### ⚙️ PLUGIN METADATA

5. **plugin.json**
   - Plugin manifest
   - Skill registration
   - Version info

---

## 🎯 How to Use This Skill

### Option 1: I Know What I Need
Go to **QUICK_REFERENCE.md** and find your issue in the problem matrix.

**Example:** "CSS not loading?"
```bash
rm -rf .next && npm run dev
```

### Option 2: I'm Debugging
Start with **TROUBLESHOOTING_TREE.md** and answer the decision tree questions.

**Example Flow:**
- "Is CSS/JS not loading?" → YES
- "Are you seeing 404 errors?" → YES
- "Solution: Clear Cache" → `rm -rf .next && npm run dev`

### Option 3: I Want Details
Read **SKILL.md** for your specific issue and get in-depth explanation.

**Example:** CSS Not Loading issue → See Section 1 with root causes and solutions

### Option 4: I'm in Emergency Mode
Jump to "Emergency Commands" section in QUICK_REFERENCE.md or SKILL.md

---

## 🔧 Issues Covered (10 Total)

✅ CSS Not Loading (404 Errors)
✅ Large node_modules Blocking GitHub Push
✅ Missing Configuration Files
✅ Dev Server Cache Issues
✅ Header/Layout Not Full Width
✅ Git Branch Conflicts & Submodules
✅ Port Already in Use
✅ String Escaping and Template Errors
✅ CSS Module Import Issues
✅ Git History & Reset Recovery

---

## 📋 File Size Summary

| File | Size | Purpose |
|------|------|---------|
| SKILL.md | 11K | Detailed solutions |
| TROUBLESHOOTING_TREE.md | 6.9K | Decision trees |
| QUICK_REFERENCE.md | 2.0K | Quick lookup |
| README.md | 4.8K | Overview |
| plugin.json | 521B | Configuration |
| **Total** | **~25K** | Complete skill set |

---

## 🚦 Quick Navigation by Symptom

**"CSS is not loading"**
→ QUICK_REFERENCE.md → "CSS 404" OR SKILL.md → Section 1

**"Can't push to GitHub"**
→ TROUBLESHOOTING_TREE.md → "GitHub Push Issues" OR SKILL.md → Section 2

**"Dev server won't start"**
→ TROUBLESHOOTING_TREE.md → "Dev Server Issues" OR SKILL.md → Section 4 & 7

**"Missing files or configs"**
→ QUICK_REFERENCE.md → Problem Matrix OR SKILL.md → Section 3

**"Git is broken"**
→ TROUBLESHOOTING_TREE.md → "Git History & Commits" OR SKILL.md → Section 6 & 10

**"I need a quick command"**
→ QUICK_REFERENCE.md → Emergency Commands

**"I want to understand the problem"**
→ TROUBLESHOOTING_TREE.md → Examples: Real Scenarios

**"I need to prevent this next time"**
→ SKILL.md → Prevention Tips OR TROUBLESHOOTING_TREE.md → Prevention Checklist

---

## 💡 Reading Recommendations

**First Time Users:**
1. Read README.md (2 min)
2. Skim TROUBLESHOOTING_TREE.md (3 min)
3. Bookmark QUICK_REFERENCE.md
4. Reference SKILL.md as needed

**Experienced Users:**
1. Jump directly to QUICK_REFERENCE.md
2. Use TROUBLESHOOTING_TREE.md for new issues
3. Consult SKILL.md for details

**In Crisis Mode:**
1. Go to QUICK_REFERENCE.md → Emergency Commands
2. Run the command for your issue
3. Come back and read SKILL.md section for that issue later

---

## 🎓 Learning Path

### Level 1: Quick Fix (5 minutes)
1. Identify your problem from the list
2. Find it in QUICK_REFERENCE.md
3. Run the command
4. Move on

### Level 2: Understanding (15 minutes)
1. Use TROUBLESHOOTING_TREE.md to diagnose
2. Read relevant SKILL.md section
3. Understand WHY the fix works
4. Document the lesson

### Level 3: Prevention (30 minutes)
1. Read TROUBLESHOOTING_TREE.md → Prevention Checklist
2. Read SKILL.md → Prevention Tips
3. Set up git hooks or automated checks
4. Run pre-push checklist before commits

---

## 🔐 Safety Levels

**🟢 Always Safe (No Risk)**
- `git status`
- `git diff`
- `rm -rf .next`
- `npm run dev`
- Hard refresh browser

**🟡 Careful (Review First)**
- `git reset --soft HEAD~1`
- `git rm --cached file`
- `git checkout -- file`

**🔴 Dangerous (Only If Needed)**
- `git reset --hard HEAD`
- `git push -f`
- `git branch -D`

See TROUBLESHOOTING_TREE.md for full safety guide.

---

## 📞 How to Report Issues with This Skill

This skill was built from real development issues. If you:
- Find an issue that's not covered
- Have a better solution for something
- Want to add a new problem category
- Find unclear documentation

The skill source is at:
`/Users/d.crowley/.claude/plugins/user-plugins/git-github-failsafe/`

---

## 🎉 You're All Set!

The **Git & GitHub Failsafe** skill is now installed and ready to use.

**Next time you encounter an issue, just:**
1. Say "I'm getting CSS 404 errors" (or your issue)
2. I'll automatically use this skill
3. OR explicitly say "use the git-github-failsafe skill"

**Bookmark these files:**
- QUICK_REFERENCE.md for fast answers
- TROUBLESHOOTING_TREE.md for diagnosis

Happy coding! 🚀
