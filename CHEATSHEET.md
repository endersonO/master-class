# Claude Code - Cheat Sheet 📋

## 🚀 Quick Installation

```bash
# 1. Install extension in VSCode
# Search: "Claude Code" in Extensions (Cmd+Shift+X)

# 2. Configure API key
# Cmd+Shift+P → "Claude: Set API Key"

# 3. Open Claude panel
# Cmd+Shift+P → "Claude: Open"
# Or click Claude icon in Activity Bar
```

---

## ⌨️ Basic Commands

| Command | Function | When to use |
|---------|---------|-------------|
| `/help` | See complete help | When you're lost |
| `/model` | Switch model (opus/sonnet/haiku) | Adjust cost/quality |
| `/clear` | Clear conversation | Context/topic change |
| `/memory` | See what it knows about the project | Debugging, verify indexing |

---

## 🧠 Model Selection

### Opus 4.5 💰💰💰 (More expensive, more powerful)
**When:**
- Complex architecture
- New algorithms
- Very difficult debugging
- "I don't even know where to start"

**Example:**
```
/opus
Design a distributed consensus system for AICFL
that handles network partitions and state conflicts
```

### Sonnet 3.5 💰 (Balanced - DEFAULT)
**When:**
- Day-to-day work
- Moderate refactorings
- Code reviews
- Standard features

**Example:**
```
/sonnet
Refactor the _execute_deletion method for better readability
and separate collection logic from update logic
```

### Haiku ⚡ (Fast and cheap)
**When:**
- Documentation
- Simple tests
- Repetitive changes
- Formatting

**Example:**
```
/haiku
Generate Google-style docstrings for all methods
in the ClusterManager class
```

---

## 📝 Prompt Templates

### For Reading/Exploration
```
Read [file.py] and explain to me:
1. What it does in general terms
2. What are the 3 most important functions
3. What external dependencies it uses
```

### For Editing
```
In [file.py], modify the [method_name] method to:
- [specific goal]
Keep the existing style and respect type hints.
```

### For Debugging
```
I have this error: [paste stack trace]

The context is: [brief description]

Read [relevant files] and investigate:
1. Root cause
2. Why is it happening
3. How to fix it without breaking other things
```

### For Code Review
```
Review [file or selection] looking for:
1. Potential bugs
2. Performance issues
3. Security issues
4. Readability improvements

Prioritize by impact. Give me concrete examples.
```

### For Git
```
Analyze the current changes (git diff) and create a commit
with a message that explains WHAT changed and WHY.
Follow the style of previous commits (git log).
```

---

## 🛠️ Custom Commands

### File Structure
**Location:** `.claude/commands/[name].md`

**Template:**
```markdown
---
model: claude-sonnet-4-5-20250929
---

# Command Title

Description of what this command does.

Specific instructions for Claude:
1. Step 1
2. Step 2
3. ...

Expected output format or style to follow.
```

### Example: /review
```markdown
---
model: claude-sonnet-4-5-20250929
---

# Code Review Command

Analyze the selected code focusing on:
1. **Correctness**: Bugs, edge cases
2. **Security**: Common vulnerabilities
3. **Performance**: Obvious bottlenecks
4. **Maintainability**: Readability, complexity

Prioritize by impact (🔴 CRITICAL, 🟡 MEDIUM, 🟢 NICE).
Don't make changes, only analyze.
```

### Example: /test
```markdown
---
model: claude-3-5-haiku-20241022
---

# Test Generator

Generate unit tests for the selected code using:
- pytest (Python) / Jest (JS)
- Coverage: normal cases + edge cases + errors
- Pattern: Arrange-Act-Assert
- Names: test_should_do_X_when_Y()
```

---

## 🚫 .claudeignore

**Location:** Project root

**What to ignore:**
```
# Build artifacts
__pycache__/
*.pyc
*.pyo
build/
dist/

# Virtual environments
.venv/
venv/
ENV/

# IDEs
.vscode/
.idea/
*.swp

# Data (usually large)
*.csv
*.json.gz
data/
datasets/

# Models
*.h5
*.pth
*.pkl
models/
checkpoints/

# Logs
*.log
logs/

# OS
.DS_Store
Thumbs.db
```

**Why:** Reduces cost, speeds up searches, improves focus

---

## 💡 Pro Tips

### 1. Context Comments
Guide Claude with special comments:
```python
# @claude: This function is critical for the system,
# be very careful with breaking changes
def critical_function():
    pass
```

### 2. Smart Selection
- Select code → automatically in context
- Useful for "analyze THIS method" without ambiguity

### 3. Shift+Enter
- Write multi-line prompts without sending
- Useful for complex instructions

### 4. Iteration
Don't expect perfection on first try:
```
Prompt 1: "Refactor this function"
Claude: [makes changes]
Prompt 2: "Good, but keep the original type hints"
Claude: [adjusts]
Prompt 3: "Perfect, now add docstring"
```

### 5. Explicit References
```
❌ "Fix the bug"
✅ "Fix the bug in server/core/cluster_manager.py line 245"
```

---

## 🐛 Troubleshooting

### Claude modified the wrong file
**Solution:**
- Select specific code before the prompt
- Or mention complete path: `in server/core/file.py`

### Claude can't find my function
**Solution:**
```
/memory  # See what is indexed
# If missing:
Read all files in [directory] first
```

### Broken indentation after edit
**Solution:**
```
The indentation is wrong. Rewrite using exactly
4 spaces for each indentation level.
```

### Claude is too verbose
**Solution:**
- Add to custom command: "Concise responses"
- Or in prompt: "Respond in maximum 3 bullet points"

### How to undo changes?
**Solution:**
- `git checkout -- file.py` (if in git)
- `Cmd+Z` in editor (Claude doesn't block undo)
- Ask Claude: "Revert changes to file X"

---

## 📊 Quick Comparison

### Claude Code vs GitHub Copilot

| Feature | Claude Code | GitHub Copilot |
|----------------|-------------|----------------|
| **Type** | AI assistant | AI autocompletion |
| **Main use** | Refactoring, architecture, debugging | Write code fast |
| **Context** | Entire workspace | Current file + some neighbors |
| **Editing** | Multi-file | Inline |
| **Chat** | Conversational | Limited |
| **Git** | Complete integration | Limited |
| **Cost** | API ($20-50/month) | $10/month (individual) |

**Recommendation:** Use both. They're complementary.

---

## ✅ Setup Checklist

**Basic:**
- [ ] Extension installed
- [ ] API key configured
- [ ] Claude panel open
- [ ] Tested with simple prompt

**Intermediate:**
- [ ] Created 3+ custom commands
- [ ] Configured .claudeignore
- [ ] Understood model selection
- [ ] Made 1 commit with Claude

**Advanced:**
- [ ] Custom commands for your specific stack
- [ ] Configured hooks (pre-commit, etc)
- [ ] Defined team workflow
- [ ] Monitored cost metrics

---

## 🎓 Practice Exercises

### Exercise 1: Exploration
```
Goal: Familiarize yourself with your codebase
Prompt: "Analyze the project structure and give me a summary
        of what each main directory does"
```

### Exercise 2: Code Review
```
Goal: Find bugs with Claude
Select: Your most complex function
Prompt: "/review" (or manual review if you don't have the command)
```

### Exercise 3: Refactoring
```
Goal: Improve readability
Select: Function with >50 lines
Prompt: "Refactor this function dividing it into smaller submethods.
        Keep the exact same behavior."
```

### Exercise 4: Testing
```
Goal: Increase coverage
Select: Function without tests
Prompt: "/test" (or generate tests manually)
Then: Run the generated tests
```

### Exercise 5: Real Debugging
```
Goal: Solve bug from your backlog
1. Reproduce the error
2. Copy stack trace
3. Prompt: "I have this error: [paste]. Investigate root cause."
4. Follow Claude's suggestions
5. Verify the fix
```

---

## 📚 Additional Resources

**Documentation:**
- https://docs.anthropic.com/claude/docs
- https://github.com/anthropics/claude-code

**Community:**
- Discord: discord.gg/anthropic
- Reddit: r/ClaudeAI
- Twitter: @AnthropicAI

**Learn more:**
- Anthropic Cookbook: https://github.com/anthropics/anthropic-cookbook
- Prompt Engineering Guide: https://docs.anthropic.com/claude/docs/prompt-engineering

---

## 🆘 Quick Help

**Something not working?**
1. Verify API key: Settings → Extensions → Claude Code
2. Check logs: Output → Claude Code (dropdown)
3. Restart VSCode
4. Reinstall extension if it persists

**Questions or bugs?**
- GitHub Issues: https://github.com/anthropics/claude-code/issues
- Discord #claude-code channel

---

**Save this cheat sheet for quick reference! 🚀**
