# Slides Outline - Claude Code Master Class

## Slide 1: Cover
**Claude Code: From Tutorial to Real Practice**
- Your name
- Date
- "1 hour of hands-on experience"

---

## Slide 2: What This Class Is NOT
❌ Repeating Anthropic's tutorial
❌ Theory without practice
❌ "Claude can do everything"

✅ Real use in complex project (AICFL)
✅ Configurations that DO matter
✅ Common mistakes and how to avoid them

---

## Slide 3: Claude Web vs Claude Code

| Feature | Claude Web | Claude Code |
|----------------|------------|-------------|
| **Access** | Browser | VSCode integrated |
| **Context** | Only what you copy | Entire workspace |
| **Editing** | Manual copy-paste | Direct in files |
| **Git** | Not integrated | Smart commits |
| **Terminal** | No | Yes (test execution, etc) |
| **Cost** | Free/Pro ($20/month) | API ($20-50/month depending on usage) |

---

## Slide 4: My Real Case - AICFL
**Project:** Adaptive Federated Learning System
- **Complexity:** 447 lines in cluster_manager.py
- **Challenge:** Distributed state, node synchronization
- **Result:** Claude understood "FEDn v1.0" patterns without explanation

```python
# Example of handled complexity
def delete_phase(self):
    """Execute cluster deletion phase logic."""
    # Coordination between multiple combiners
    # Persistent storage pattern
    # Threshold-based deletion (DF/th_del)
```

---

## Slide 5: The Golden Rule
# "Claude ALWAYS reads before writing"

**❌ Bad prompt:**
```
Add logging to delete_phase method
```

**✅ Good prompt:**
```
Read cluster_manager.py and add logging to delete_phase method
following the existing self.logger pattern
```

**Why:** Maintains consistency, understands context, respects style

---

## Slide 6: Essential Commands
```bash
/help      # Complete help
/model     # Switch between opus/sonnet/haiku
/clear     # New conversation (context change)
/memory    # What it knows about the project
```

**Live demo of each one**

---

## Slide 7: Custom Commands - The True Power

```
.claude/commands/
├── opus.md       🧠 Complex architecture
├── sonnet.md     ⚖️ Daily work
├── haiku.md      ⚡ Quick tasks
├── review.md     🔍 Code review
├── debug.md      🐛 Debugging
├── doc.md        📝 Documentation
├── explain.md    👨‍🏫 Teaching mode
└── test.md       🧪 Test generation
```

**"They're like having 8 specialized assistants"**

---

## Slide 8: Demo - Custom Command /review

**Input:** Select code + `/review`

**Expected output:**
```
🔴 CRITICAL:
- Race condition in message collection (line 234)

🟡 MEDIUM:
- N+1 queries in cluster data reads
- _execute_deletion function too long (70+ lines)

🟢 NICE TO HAVE:
- Add type hints for cluster_data dict
```

---

## Slide 9: Model Selection Strategy

| Model | When | Cost | Example |
|--------|--------|-------|---------|
| **Opus 4.5** | New architecture, complex algorithms | 💰💰💰 | "Design distributed consensus system" |
| **Sonnet 3.5** | Day to day, refactors, reviews | 💰 | "Improve readability of this function" |
| **Haiku** | Docs, tests, repetitive | 💸 | "Generate docstrings for all methods" |

**Rule of thumb:** Start with Sonnet, upgrade to Opus if stuck, downgrade to Haiku for simple tasks

---

## Slide 10: Plan Mode - When to Use It

**YES use Plan Mode:**
- ❓ Don't know exactly how to implement
- 📁 Refactoring > 3 files
- 🏗️ New feature architecture
- 🤔 Multiple possible approaches

**NO use Plan Mode:**
- ✏️ Obvious/small changes
- 🐛 Simple bug fix
- 📝 Documentation

**Demo:** "Design backup system before delete_phase"

---

## Slide 11: Git Integration

**Claude can:**
1. Analyze `git diff`
2. Read `git log` for commit style
3. Write contextual messages
4. Execute `git commit` with Co-Authored-By

**Live demo:**
```
Prompt: "Create a commit of this change"

Result:
✅ git status
✅ git diff
✅ Change analysis
✅ Professional commit message
```

---

## Slide 12: .claudeignore - Crucial Optimization

```
# Python
__pycache__/
*.pyc
.venv/

# Data (very large)
*.csv
*.parquet
data/

# Models
*.pth
checkpoints/
```

**Benefits:**
- ⚡ Faster searches
- 💰 Less tokens = less cost
- 🎯 Better focus (no noise)

---

## Slide 13: Pro Tips

**1. Context Comments**
```python
# @claude: This function is critical, careful with breaking changes
def critical_function():
    pass
```

**2. Shift+Enter** → Multi-line without sending

**3. Selection matters** → Selected code = automatically in context

**4. Drag & Drop** → Images/diagrams → Claude analyzes them

---

## Slide 14: Troubleshooting - Top 5 Problems

| Problem | Solution |
|----------|----------|
| "Modified wrong file" | Select code or mention exact path |
| "Can't find my function" | `/memory` to check indexing |
| "Broken indentation" | `"Use exactly 4 spaces"` |
| "Too verbose" | `"Respond in max 3 bullet points"` |
| "How to undo?" | `git checkout --` or Cmd+Z |

---

## Slide 15: FAQ

**How much does it cost?**
$20-50/month for active development. Tips: use Haiku, configure .claudeignore

**Is it safe?**
Yes. Your code is NOT used for training (commercial API)

**Offline?**
No, requires Anthropic API

**Replace Copilot?**
Complementary. Copilot = autocompletion. Claude = architecture/debugging

---

## Slide 16: Real Case - AICFL Bug

**Problem:**
Empty clusters deleted immediately → race conditions

**Solution with Claude:**
```
Prompt: "Empty clusters should use DF/th_del
too, not be deleted immediately"

Result: ✅ Modified logic correctly
          ✅ Maintained existing pattern
          ✅ Added explanatory comments
```

**Time:** 2 minutes vs ~30 minutes manually

---

## Slide 17: Resources

**Official:**
- https://docs.anthropic.com/claude/docs
- https://github.com/anthropics/claude-code

**My example configuration:**
- github.com/[your-repo]/claude-configs
- Custom commands
- .claudeignore templates

**Community:**
- Discord: discord.gg/anthropic

---

## Slide 18: Post-Class Task

**For today/tomorrow:**
1. ✅ Install Claude Code
2. ✅ Configure 3 custom commands minimum
3. ✅ Create .claudeignore
4. ✅ Make 1 commit with Claude

**For this week:**
1. Use Plan Mode for 1 complex feature
2. Compare costs: Opus vs Sonnet vs Haiku
3. Share your best custom command on Discord

---

## Slide 19: Final Message

# Claude Code amplifies your expertise, doesn't replace it

**It's your:**
- 🔍 24/7 code reviewer
- 📚 Unknown codebase explorer
- ⚡ Rapid prototyper
- 👨‍🏫 Mentor for learning patterns

**The keys:**
1. **Clear context** → custom commands, specific prompts
2. **Iteration** → don't expect perfection on first try
3. **Validation** → YOU are responsible for the final code

---

## Slide 20: Q&A

# Questions?

**Contact me:**
- Email: [your email]
- GitHub: [your user]
- Discord: [your user]

**Shared resources:**
- Repository with examples
- Recording of this class
- Detailed guide (PDF)

---

## Extra Slide: Success Metrics

**If today you learned to:**
- ✅ Configure basic Claude Code
- ✅ Use /model to switch contexts
- ✅ Create 1 custom command
- ✅ Understand when to use each model
- ✅ Integrate with your git workflow

**The class was successful! 🎉**
