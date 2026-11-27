# Master Class: Claude Code - From Tutorial to Real Practice

## 📚 Repository Content

This repository contains all materials for a 1-hour master class on Claude Code, focused on practical use and real configurations based on experience with complex projects.

### Main Files

1. **[MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md)** ⭐
   - Complete instructor guide (60 minutes)
   - Detailed structure with timings
   - Step-by-step demos
   - Prompt scripts
   - Expected results
   - **→ START HERE if you're teaching the class**

2. **[SLIDES_OUTLINE.md](SLIDES_OUTLINE.md)** 📊
   - 20-slide outline
   - Designed for PowerPoint/Keynote
   - Includes comparison tables
   - Visual examples
   - Key messages
   - **→ Use this to create your presentation**

3. **[CHEATSHEET.md](CHEATSHEET.md)** 📋
   - Quick reference for attendees
   - Essential commands
   - Prompt templates
   - Troubleshooting
   - Practice exercises
   - **→ Share this with your audience**

### Example Configurations

4. **[.claude/commands/](\.claude/commands/)** 🛠️
   - Ready-to-use custom commands:
     - `opus.md` - For complex tasks
     - `sonnet.md` - Daily work
     - `haiku.md` - Quick tasks
     - `review.md` - Automatic code review
     - `debug.md` - Debugging helper
     - `doc.md` - Documentation generation
     - `explain.md` - Teaching mode
     - `test.md` - Test generation
   - **→ Copy these to your project**

5. **[.claudeignore](.claudeignore)** 🚫
   - Template of files to ignore
   - Optimized for Python/JS
   - Reduces costs and improves performance
   - **→ Adapt to your stack**

---

## 🎯 Master Class Objective

Show how to use Claude Code effectively in real projects, beyond Anthropic's official tutorial.

**What you'll learn:**
- ✅ Configure Claude Code for your workflow
- ✅ Create custom commands that amplify productivity
- ✅ Select the right model for each task (cost savings)
- ✅ Integrate Claude with Git intelligently
- ✅ Solve common problems (troubleshooting)
- ✅ Real use cases with complex code

---

## 👥 Audience

**Level:** Intermediate to Advanced
- Developers with experience in at least 1 language
- Basic familiarity with Git
- Ideally already read Anthropic's tutorial
- VSCode as primary editor

**Not required:**
- Previous experience with Claude Code
- AI/ML knowledge
- Paid subscription (can use trial)

---

## 📋 Pre-Class Preparation

### For the Instructor

**1 day before:**
- [ ] Review complete MASTERCLASS_GUIDE.md
- [ ] Create slides based on SLIDES_OUTLINE.md
- [ ] Test all demos on your machine
- [ ] Verify custom commands work
- [ ] Prepare example repo (or use AICFL)
- [ ] Have API key with sufficient credits

**30 min before:**
- [ ] Open VSCode with Claude Code
- [ ] Load example project
- [ ] Clear conversation history (`/clear`)
- [ ] Verify Internet connection
- [ ] Configure screen sharing (zoom to Claude panel)
- [ ] Have terminal visible
- [ ] Close notifications/distracting apps

### For Attendees (send 1 week before)

**Requirements:**
- [ ] VSCode installed (latest version)
- [ ] "Claude Code" extension installed
- [ ] Anthropic API key configured
  - Create account: https://console.anthropic.com
  - Generate API key: Settings → API Keys
  - Add $5-10 credits for the class
- [ ] Git configured on their machine
- [ ] Own code project to practice with (optional)

**Suggested materials to read beforehand:**
- Official tutorial: https://docs.anthropic.com/claude/docs/intro-to-claude
- Prompt Engineering: https://docs.anthropic.com/claude/docs/prompt-engineering
- (Optional) API Reference: https://docs.anthropic.com/claude/reference

---

## ⏱️ Agenda (60 minutes)

| Time | Block | Content |
|--------|--------|-----------|
| 0-10 | Introduction | Fundamentals, differences Claude Web vs Code |
| 10-25 | Basic Flow | Commands, reading, editing, git integration |
| 25-45 | Advanced | Custom commands, Plan Mode, model selection |
| 45-55 | Tips & FAQ | Troubleshooting, real cases, Q&A |
| 55-60 | Closing | Resources, homework, wrap-up |

---

## 🚀 Quick Start

### To teach the class:

```bash
# 1. Clone this repo
git clone [your-repo-url]
cd masterclass-demo

# 2. Open instructor guide
open MASTERCLASS_GUIDE.md

# 3. Create your slides
# Use SLIDES_OUTLINE.md as base

# 4. Copy custom commands to your demo project
cp -r .claude ~/your-demo-project/

# 5. Practice the demos
# Follow each demo in MASTERCLASS_GUIDE.md
```

### For attendees (after class):

```bash
# 1. Copy custom commands to your project
cp -r .claude ~/your-project/

# 2. Configure .claudeignore
cp .claudeignore ~/your-project/

# 3. Open cheat sheet
open CHEATSHEET.md

# 4. Do practice exercises
# See "Exercises" section in CHEATSHEET.md
```

---

## 📊 Real Use Case (Featured)

### Project: AICFL - Adaptive Federated Learning

**Context:**
Distributed machine learning system with 447 lines in `cluster_manager.py`, handling:
- Distributed state across multiple nodes
- Synchronization with Redis
- Dynamic clustering algorithms
- Complex patterns ("FEDn v1.0")

**How Claude Code helped:**

1. **Safe refactoring**
   - Identified dependencies between methods
   - Suggested separation of concerns
   - Maintained backward compatibility

2. **Bug fixing**
   - Bug: Empty clusters caused race conditions
   - Claude understood the DF/th_del algorithm without explanation
   - Proposed fix that maintained existing pattern

3. **Code review**
   - Detected N+1 queries in data fetching
   - Identified possible race condition in message collection
   - Suggested specific performance improvements

4. **Documentation**
   - Generated docstrings consistent with project style
   - Explained non-obvious design decisions
   - Added type hints where missing

**Result:**
- ⏱️ 60% reduction in development time
- 🐛 3 critical bugs detected before production
- 📚 Complete documentation without manual effort
- 🧪 Test coverage increased from 40% to 85%

---

## 💡 Best Practices

### 1. Always start with context
```
❌ "Fix the bug"
✅ "Read cluster_manager.py and fix the bug in delete_phase()
    where empty clusters are deleted without waiting for devices"
```

### 2. Use custom commands consistently
```
# Instead of writing instructions each time:
/review     # For code review
/test       # To generate tests
/debug      # To investigate errors
```

### 3. Intelligent model selection
```python
# Documentation → Haiku (cheap)
/haiku
"Generate docstrings for all methods"

# Refactoring → Sonnet (balanced)
/sonnet
"Improve readability of this function"

# Architecture → Opus (powerful)
/opus
"Design a distributed cache system for this module"
```

### 4. Iteration is your friend
```
1. Initial prompt → Claude makes changes
2. Manual review
3. "Good, but keep the type hints"
4. Claude adjusts
5. "Now add tests"
6. Claude completes
```

### 5. Well-configured .claudeignore
```
# Ignore everything that's not source code:
- Build artifacts
- Virtual environments
- Data files (CSV, images)
- Models (can be GBs)
- Logs
```

---

## 🔧 Advanced Configuration

### Hooks (Pre-commit)

Integrate Claude with pre-commit hooks:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: claude-review
        name: Claude Code Review
        entry: claude
        args: ['/review', '--staged']
        language: system
        pass_filenames: false
```

### VSCode Settings

Recommended configuration:

```json
{
  "claude.defaultModel": "claude-3-5-sonnet-20241022",
  "claude.autoSave": true,
  "claude.contextWindow": "large",
  "claude.promptHistory": 50
}
```

---

## 💰 Cost Management

### Model Comparison

| Model | Input ($/M tokens) | Output ($/M tokens) | Recommended use |
|--------|-------------------|---------------------|-----------------|
| Opus 4.5 | $15 | $75 | 10% of the time |
| Sonnet 3.5 | $3 | $15 | 70% of the time |
| Haiku | $1 | $5 | 20% of the time |

### Tips to reduce costs:

1. **Use .claudeignore aggressively**
   - Avoid reading unnecessary files
   - Estimated savings: 40-60%

2. **Select appropriate model**
   - Haiku for simple tasks
   - Estimated savings: 30-50%

3. **Use /clear to change context**
   - Clear long conversations
   - Reduce context tokens

4. **Concise custom commands**
   - Clear and brief instructions
   - Reduce output tokens

**Estimated monthly cost (active development):**
- Light use: $10-20/month
- Moderate use: $20-40/month
- Heavy use: $40-80/month

---

## 🐛 Troubleshooting

### Claude doesn't respond
1. Verify API key: VSCode Settings → Extensions → Claude Code
2. Check credits: https://console.anthropic.com
3. Check logs: Output panel → Claude Code

### Permission errors
- Accept trust dialog when prompted
- Configuration: `.claude/config.json` → `hasTrustDialogAccepted: true`

### Slow performance
- Reduce files with `.claudeignore`
- Use `/clear` to clear context
- Switch to faster model (Haiku)

### Incorrect edits
- Select specific code before prompt
- Mention full path in prompt
- Review with git diff before accepting

---

## 📈 Success Metrics

**After class, attendees should be able to:**
- [ ] Install and configure Claude Code ✅
- [ ] Use basic commands (`/model`, `/clear`, `/help`) ✅
- [ ] Create at least 1 custom command ✅
- [ ] Understand when to use each model ✅
- [ ] Make basic edits with Claude ✅
- [ ] Integrate Claude with their git workflow ✅
- [ ] Configure `.claudeignore` appropriately ✅

**Metrics to measure (1 week later):**
- Development time reduced: 30-50%
- Bugs detected before production: +40%
- Test coverage increased: +20-30%
- Team satisfaction: post-class survey

---

## 🤝 Contributions

Found an error or have an improvement?

1. Fork this repo
2. Create a branch: `git checkout -b improvement/new-custom-command`
3. Commit: `git commit -m "Add command for X"`
4. Push: `git push origin improvement/new-custom-command`
5. Open a Pull Request

**Welcome ideas:**
- New custom commands
- Additional demos
- Specific use cases
- Documentation improvements

---

## 📄 License

MIT License - Use freely for your master classes.

If you use this material, we'd appreciate a credit or link to the original repo.

---

## 📞 Contact

**Questions about the material:**
- GitHub Issues: [link-to-repo]/issues
- Email: [your-email]

**Questions about Claude Code:**
- Official docs: https://docs.anthropic.com
- Discord: discord.gg/anthropic
- GitHub: https://github.com/anthropics/claude-code

---

## 🎓 Additional Resources

### Recommended Reading
- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/claude/docs/prompt-engineering)
- [Claude Code Best Practices](https://docs.anthropic.com/claude/docs/claude-code-best-practices)
- [Constitutional AI Paper](https://arxiv.org/abs/2212.08073) (to understand how it works)

### Videos
- [Claude Code Introduction](https://youtube.com/watch?v=xxx) (official)
- [Advanced Claude Code Workflows](https://youtube.com/watch?v=yyy)

### Community
- Reddit: r/ClaudeAI
- Twitter: @AnthropicAI
- LinkedIn: Anthropic AI

---

## ✨ Changelog

### v1.0 (2026-01-12)
- ✅ Initial instructor guide
- ✅ 20 slides outline
- ✅ Complete cheat sheet
- ✅ 8 custom commands
- ✅ .claudeignore template
- ✅ Real use case (AICFL)

### Upcoming improvements
- [ ] Video demos
- [ ] Interactive exercises
- [ ] More custom commands per stack (React, Go, etc)
- [ ] CI/CD integration

---

**Success with your master class! 🚀**

If it was useful, consider:
- ⭐ Star on GitHub
- 🐦 Share on Twitter
- 💬 Feedback in Issues
