# Master Class: Claude Code in Action
## Instructor Guide - 60 minutes

---

## 🎯 OBJECTIVE
Show practical use of Claude Code for software development, based on real experience with complex projects (AICFL, federated learning).

---

## 📋 PRE-CLASS CHECKLIST

- [ ] Have VSCode open with Claude Code installed
- [ ] AICFL project loaded (`/Users/enderson/Documents/AICFL-module/aicfl-core`)
- [ ] Integrated terminal visible
- [ ] Custom commands configured (show `.claude/commands/`)
- [ ] Git configured for commit demos
- [ ] Have example code with "problem" prepared for debugging

---

## 🗓️ STRUCTURE (60 min)

### BLOCK 1: Fundamentals (10 min)

#### 1.1 What is Claude Code? (3 min)
**Show:**
```bash
claude --version
```

**Explain key differences:**
| Claude Web | Claude Code |
|------------|-------------|
| Isolated chat | Complete project context |
| Manual copy-paste | Direct file editing |
| No execution | Integrated terminal |
| Free/Pro | Requires API key |

**Quick demo:**
- Open Claude panel in VSCode (Cmd+Shift+P → "Claude")
- Show how it "sees" the entire workspace

#### 1.2 My Real Use Case (4 min)
**Share screen: `cluster_manager.py`**

Explain context:
- Project: Adaptive Federated Learning System (AICFL)
- Complexity: 447 lines, distributed state management
- Challenge: Multiple patterns ("FEDn v1.0"), complex synchronization

**Live prompt:**
```
Explain what the delete_phase() method does in cluster_manager.py
and what are the most important design decisions
```

**Expected result:** Claude reads the file and explains the cluster deletion algorithm, mentioning:
- Threshold-based deletion (DF/th_del)
- Coordination between combiners
- Persistent storage pattern

#### 1.3 First Golden Rule (3 min)
**"Claude always reads before writing"**

Show BAD vs GOOD example:
```
❌ BAD: "Add logging to delete_phase method"
✅ GOOD: "Read cluster_manager.py and add logging to delete_phase method
          following the existing logger pattern"
```

---

### BLOCK 2: Basic Workflow (15 min)

#### 2.1 Essential Commands (3 min)
Show in Claude terminal:
```bash
/help      # Complete help
/model     # Switch between opus/sonnet/haiku
/clear     # Clear conversation (useful for context change)
/memory    # See what Claude remembers about the project
```

**Interactive demo:**
- Run `/memory` to show what it "knows" about the project
- Run `/model` to teach model selection

#### 2.2 Intelligent Reading (4 min)
**Prompt:**
```
Find all places where cluster state is updated
in the codebase. Give me a list with file:line
```

**Show how Claude:**
1. Uses `Grep` tool (ripgrep internally)
2. Reads relevant files
3. Returns clickable references: `[cluster_manager.py:378](server/core/cluster_manager.py#L378)`

#### 2.3 Collaborative Editing (5 min)
**Real case: Improve a comment**

Select lines 150-160 of `cluster_manager.py` and do:

**Prompt:**
```
This "Defensive check" comment is not very clear.
Rewrite it explaining WHAT can fail and WHY
```

**Observe:**
- Claude uses `Read` tool first
- Uses `Edit` tool (doesn't rewrite entire file)
- Respects exact indentation

#### 2.4 Git Integration (3 min)
**Smart commit demo:**

1. Make a small change (e.g., the previous comment)
2. Prompt: `Create a commit of this change`
3. Observe how Claude:
   - Runs `git status`
   - Runs `git diff`
   - Analyzes the change
   - Writes a contextual commit message
   - Runs `git commit` with Co-Authored-By

**Expected message:**
```
Improve documentation for cluster deletion safety checks

Clarify defensive null checks in delete_phase() to explain
potential failure modes when cluster data is missing or malformed.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

---

### BLOCK 3: Advanced Features (20 min)

#### 3.1 Custom Commands - The Real Power (7 min)

**Show structure:**
```bash
tree .claude/
.claude/
└── commands/
    ├── opus.md       # Complex tasks
    ├── sonnet.md     # Daily work
    ├── haiku.md      # Simple tasks
    ├── review.md     # Code review
    ├── debug.md      # Debugging helper
    ├── doc.md        # Documentation
    ├── explain.md    # Teaching mode
    └── test.md       # Test generation
```

**Demo each command:**

**a) `/review` (2 min)**
Select `_execute_deletion()` method:
```
/review
```

Expected result: analysis of:
- Potential bug: race condition in message collection
- Security: delete_clusters input validation
- Performance: N+1 queries when reading cluster data
- Maintainability: very long function (70+ lines)

**b) `/debug` (2 min)**
Prompt:
```
/debug

I have an error where some clusters are deleted but still
appear in a combiner's list. What could be happening?
```

Result: Claude investigates synchronization between:
- Global cluster list (cluster_manager)
- Per-combiner cluster lists (combiner.clusters)
- Update timing

**c) `/test` (2 min)**
Select `find_in()` method:
```
/test
```

Result: generates tests like:
```python
def test_find_in_should_select_clients_below_threshold():
    """When clients have loss <= CB, they should be selected."""
    # Arrange
    cluster_data = {
        "CB": 0.5,
        "clients": ["client1", "client2", "client3"]
    }
    # ... etc
```

**d) `/explain` (1 min)**
For documentation or teaching:
```
/explain

Select the get_cluster_data() method
```

#### 3.2 Plan Mode (5 min)

**When to use it:**
- You don't know exactly how to implement something
- Large refactoring (>3 files)
- New feature architecture

**Demo:**
```
I want to add an automatic backup mechanism before each
delete_phase. Enter plan mode and design the solution.
```

**Observe how Claude:**
1. Reads relevant files
2. Identifies integration points
3. Proposes architecture
4. Asks for approval BEFORE writing code

**Expected plan:**
```markdown
# Plan: Cluster Deletion Backup System

## 1. Analysis
- Current deletion in `delete_phase()` is irreversible
- State stored in Redis via adapter
- Need point-in-time snapshots

## 2. Proposed Architecture
a) New BackupManager class
b) JSON snapshots before deletion
c) Restore command for recovery

## 3. Files to modify:
- cluster_manager.py (integrate backup call)
- NEW: backup_manager.py
- adapter.py (add backup methods)

## 4. Rollout:
- Step 1: Implement BackupManager
- Step 2: Add pre-deletion hook
- Step 3: Add /restore command
- Step 4: Add tests

Ready to proceed? [y/n]
```

#### 3.3 Model Selection Strategy (3 min)

**Decision table:**

| Model | When to use | Relative cost | Example |
|--------|-------------|----------------|---------|
| **Opus 4.5** | Complex architecture, new algorithms, difficult debugging | 💰💰💰 100% | Design new AICFL algorithm |
| **Sonnet 3.5** | Daily work, reviews, moderate refactors | 💰 25% | Add feature to cluster_manager |
| **Haiku** | Docs, tests, repetitive changes | 💰 10% | Write docstrings, format |

**Quick demo:**
1. `/haiku` → `"Document all ClusterManager methods"`
2. `/sonnet` → `"Refactor _execute_deletion for better readability"`
3. `/opus` → `"Design a distributed consensus algorithm for delete_phase"`

#### 3.4 Ignore Patterns (2 min)

**Show `.claudeignore`:**
```
# Python
__pycache__/
*.pyc
.venv/

# Data (usually very large)
*.csv
data/
datasets/

# Models
*.pth
*.pkl
checkpoints/
```

**Why it matters:**
- Reduces tokens/cost
- Speeds up searches
- Avoids confusion with generated files

#### 3.5 Quick Pro Tips (3 min)

**1. Context Comments**
```python
# @claude: This function is called from 3 different places,
# be careful with breaking changes
def critical_function():
    pass
```

**2. Shift+Enter for Multi-line**
(Show writing long prompt without sending)

**3. Selection Matters**
- Select code → automatically in context
- Useful for "analyze THIS specific method"

**4. Drag & Drop**
- Drag diagram image
- Claude analyzes it and generates code

---

### BLOCK 4: Troubleshooting and FAQs (10 min)

#### 4.1 Common Problems (5 min)

**Problem 1: "Claude modified the wrong file"**
- ✅ Solution: Always select code or mention exact path
- Improved prompt: `"Modify ONLY the delete_phase() method in server/core/cluster_manager.py"`

**Problem 2: "Claude can't find my function"**
- ✅ Solution: Use `/memory` to see if file is indexed
- If not: `"Read all files in server/core/ first"`

**Problem 3: "Edits broke indentation"**
- ✅ Solution: Ask to redo: `"The indentation is wrong, use exactly 4 spaces"`

**Problem 4: "Claude is too verbose"**
- ✅ Solution: Custom commands with brevity instructions
- Or: `"Respond in maximum 3 bullet points"`

**Problem 5: "How do I undo a bad change"**
- ✅ Git is your friend: `git checkout -- file.py`
- Or Cmd+Z in editor (Claude doesn't block undo)

#### 4.2 Frequently Asked Questions (5 min)

**Q: How much does it cost?**
A: Depends on Anthropic API plan. For active development ~$20-50/month.
   Tips to reduce cost:
   - Use Haiku for simple tasks
   - Well-configured `.claudeignore`
   - `/clear` to clean unnecessary context

**Q: Is it safe? Does Anthropic train with my code?**
A: No. Commercial API ≠ Claude Web. Your code is NOT used for training.
   Ref: https://www.anthropic.com/legal/commercial-terms

**Q: Does it work offline?**
A: No, requires connection to Anthropic API.

**Q: Does it replace GitHub Copilot?**
A: They're complementary:
   - Copilot: inline autocompletion, quick snippets
   - Claude Code: refactoring, architecture, debugging, review

**Q: Can I use with other languages?**
A: Yes, supports all mainstream languages: Python, JS/TS, Go, Rust, Java, etc.

**Q: Project size limit?**
A: No hard limit, but projects >100k lines need well-configured `.claudeignore`.

---

### BLOCK 5: Real Case and Closing (5 min)

#### 5.1 Complete Real Case (3 min)

**Story:**
"In AICFL I had a bug where empty clusters were deleted immediately,
causing race conditions when devices tried to join.
Let's see how I solved it with Claude."

**Demo:**
1. Show code BEFORE (commented line with immediate deletion)
2. Prompt used:
   ```
   Empty clusters are deleted immediately but should
   have a chance to receive devices in EST phase.
   Modify the logic to use DF/th_del also for empty clusters.
   ```
3. Show code AFTER (current version with MODIFICATION comment)
4. Explain that Claude:
   - Understood the AICFL algorithm context
   - Maintained existing pattern (DF/th_del)
   - Added explanatory comments

#### 5.2 Resources and Next Steps (2 min)

**Where to learn more:**
- Official docs: https://docs.anthropic.com/claude/docs/intro-to-claude
- GitHub: https://github.com/anthropics/claude-code
- Community Discord: https://discord.gg/anthropic

**Task for audience:**
1. Install Claude Code in VSCode
2. Configure at least 3 custom commands
3. Create `.claudeignore` for their project
4. Make 1 commit with Claude

**My example configuration:**
Share link to:
- Repo with demo custom commands
- `.claudeignore` template
- Model quick guide

---

## 🎬 CLOSING

**Final message:**
"Claude Code doesn't replace your expertise as a developer, it amplifies it.
It's like having a senior engineer available 24/7 for:
- Instant code review
- Exploring unknown codebases
- Rapid prototyping
- Learning new patterns

The key is:
1. **Clear context** (custom commands, selection, specific prompts)
2. **Iteration** (don't expect perfection on first try)
3. **Validation** (YOU are still responsible for the final code)

Questions?"

---

## 📊 SUCCESS METRICS

At the end of the class, the audience should be able to:
- [ ] Install and configure Claude Code
- [ ] Use basic commands (/model, /clear, /help)
- [ ] Create at least 1 custom command
- [ ] Understand when to use each model
- [ ] Make basic edits with Claude
- [ ] Integrate with their git workflow

---

## 🛠️ BACKUP SLIDES/DEMOS

If there's extra time or specific questions:

### Extra Demo 1: Multi-file Refactoring
Show refactor that touches 3+ files simultaneously

### Extra Demo 2: Test-Driven Development
Write test first, ask Claude to implement

### Extra Demo 3: Documentation Generation
Generate complete README for module

### Extra Demo 4: CLI Integration
Use claude from terminal: `claude "refactor this function"`

---

## 📝 INSTRUCTOR NOTES

- Keep prompts VISIBLE on large screen
- Pause after each demo for questions
- Share your screen with zoom to Claude panel
- Have code examples prepared in case API is slow
- Record the session to share afterwards

**Success with your master class! 🚀**
