# Live Demo Script - Claude Code Master Class

This document contains the exact script for each live demo, with ready-to-use copy-paste prompts.

---

## 🎬 DEMO 1: Code Exploration (5 min)

### Setup
- Open AICFL project in VSCode
- Claude panel visible
- File `cluster_manager.py` in workspace

### Script

**Narration:**
> "Let's see how Claude understands complex code without me explaining anything."

**Prompt (copy-paste):**
```
Analyze the file server/core/cluster_manager.py and tell me:

1. What does this class do in general terms?
2. What are the 3 most important methods?
3. What persistence pattern does it use? (describe how it saves/loads data)

Be concise, maximum 5 bullet points per question.
```

**Expected result:**
- Claude uses `Read` tool to read the file
- Identifies that it's a cluster manager for federated learning
- Mentions: `delete_phase()`, `_execute_deletion()`, `find_in()`
- Describes "FEDn v1.0 pattern" with Redis storage

**Key point to highlight:**
> "Notice that Claude didn't just read the code, but understood the CONTEXT: federated learning, distributed patterns, persistence. This is because it has access to the ENTIRE project, not just an isolated file."

---

## 🎬 DEMO 2: Automatic Code Review (5 min)

### Setup
- Select method `_execute_deletion()` (lines ~230-300)
- Have custom command `/review` configured

### Script

**Narration:**
> "Now let's ask it to do a code review. I select the code and use a custom command."

**Action:**
1. Select lines 230-300 in `cluster_manager.py`
2. Type in Claude panel: `/review`

**Expected result:**
```
🔴 CRITICAL:
- Possible race condition at line 267-275: multiple combiners
  can read messages simultaneously without lock

🟡 MEDIUM:
- N+1 queries: Line 250-260 reads cluster_data individually
  in a loop. Consider batch fetch.
- Very long function (70+ lines): makes testing and debugging difficult

🟢 NICE TO HAVE:
- Missing type hints for cluster_manager dict (line 245)
- Insufficient logging in case of partial failure
```

**Key point to highlight:**
> "This took me 10 seconds. A manual code review would take 20-30 minutes. And Claude detected a real race condition that I hadn't seen."

---

## 🎬 DEMO 3: Interactive Debugging (7 min)

### Setup
- Have a fictional "bug" ready (or real one from the project)
- `/debug` command configured

### Script

**Narration:**
> "Let's simulate a real bug I had in this project."

**Prompt (copy-paste):**
```
/debug

I have a problem where some clusters appear as deleted
in the global list (cluster_manager.clusters) but STILL appear
in a specific combiner's list (combiner.clusters).

This causes clients to try connecting to non-existent clusters.

Investigate:
1. Why is this happening?
2. Where in the code does it desynchronize?
3. How to fix it?
```

**Expected result:**
Claude should:
1. Read `_execute_deletion()` and find lines 330-340
2. Identify that global cluster list is updated BUT
3. Per-combiner cluster lists are updated later (timing issue)
4. Propose: update both atomically or add verification

**Narration during demo:**
> "Watch how Claude:
> 1. First READS the relevant code (Read tool)
> 2. Then SEARCHES for patterns (Grep tool)
> 3. ANALYZES the data flow
> 4. PROPOSES specific solution with line numbers
>
> It's like pair programming with someone who knows your ENTIRE codebase."

---

## 🎬 DEMO 4: Collaborative Editing (5 min)

### Setup
- Method `find_in()` visible
- Have git clean (no pending changes)

### Script

**Narration:**
> "Now I'm going to make a real modification to the code."

**Prompt (copy-paste):**
```
In the find_in() method of cluster_manager.py:

The comment on line 106 says "Select clients with loss <= cluster boundary"
but doesn't explain WHAT HAPPENS if no client meets the threshold.

Improve that comment explaining the fallback behavior (lines 109-111).
Keep the file's comment style.
```

**Expected result:**
```python
# Original:
# Select clients with loss <= cluster boundary
selected_clients = [client["id"] for client in client_objs if client["loss"] <= cb]

# Modified by Claude:
# Select clients with loss <= cluster boundary (CB).
# If no clients meet the threshold, fall back to selecting
# the best s clients with lowest loss to maintain minimum cluster size.
selected_clients = [client["id"] for client in client_objs if client["loss"] <= cb]
```

**Narration after:**
> "Notice that Claude:
> - Used `Read` tool first (ALWAYS reads before writing)
> - Used `Edit` tool, didn't rewrite the entire file
> - Respected exact indentation
> - Maintained existing comment style (concise but clear)"

**Show git diff:**
```bash
git diff server/core/cluster_manager.py
```

---

## 🎬 DEMO 5: Git Integration (5 min)

### Setup
- Have change from Demo 4 uncommitted
- Git properly configured

### Script

**Narration:**
> "Now I'm going to ask it to make a commit of this change."

**Prompt (copy-paste):**
```
Create a commit of this change.

Analyze the git diff and write a commit message that explains
WHAT changed and WHY it's important.

Follow the style of previous commits (you can see git log).
```

**Observe on screen:**
Claude will execute:
1. `git status` → sees the modified file
2. `git diff` → analyzes the exact change
3. `git log -5 --oneline` → sees previous commit style
4. `git commit -m "..."`

**Expected result:**
```bash
Improve documentation for cluster client selection fallback

Clarify fallback behavior in find_in() when no clients meet the
cluster boundary threshold. This prevents confusion about how
minimum cluster size (s) is maintained during client selection.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

**Key point to highlight:**
> "The commit message not only describes WHAT changed (improve comment)
> but WHY it matters (prevent confusion, explain behavior).
> Claude understood the project context just by reading the code."

---

## 🎬 DEMO 6: Custom Commands (5 min)

### Setup
- Have custom commands configured
- Show `.claude/commands/` in explorer

### Script

**Narration:**
> "Custom commands are like having specialized assistants.
> I'll show 3 that I use constantly."

### 6A: /explain (Teaching Mode)

**Action:**
- Select complete `delete_phase()` method
- Type: `/explain`

**Expected result:**
Claude explains in "teaching" mode:
```
## What does it do?
Executes the cluster deletion phase in the AICFL algorithm.

## How does it work?
1. Iterates over all clusters in current combiner
2. For each cluster, checks if it has less than `s` clients
3. Increments a "deletion factor" (DF) if under threshold
4. If DF >= th_del, marks cluster for deletion
5. Coordinates with prime combiner to execute global deletion

## Why this way?
- Threshold-based deletion avoids deleting temporarily small clusters
- Centralized coordination prevents race conditions
- Incremental DF gives clusters time to recover

## Gotchas
- Empty clusters (0 clients) are NOT deleted immediately (see line 160)
- Deletion is a 2-phase process: proposal + execution
```

**Narration:**
> "This is perfect for onboarding new devs, or for internal documentation."

### 6B: /test (Test Generation)

**Action:**
- Select `find_in()` method
- Type: `/test`

**Expected result:**
```python
import pytest
from unittest.mock import Mock, MagicMock

class TestClusterManager:

    def test_find_in_should_select_clients_below_threshold(self):
        """When clients have loss <= CB, they should be selected."""
        # Arrange
        manager = ClusterManager(adapter=Mock(), logger=Mock(), s=2, th_del=2)
        manager.adapter.get_attr_value = MagicMock(return_value={
            "clients": [
                {"id": "client1", "loss": 0.3},
                {"id": "client2", "loss": 0.5},
                {"id": "client3", "loss": 0.7}
            ]
        })
        cluster_data = {
            "CB": 0.6,
            "clients": ["client1", "client2", "client3"]
        }

        # Act
        result = manager.find_in(cluster_data)

        # Assert
        assert set(result) == {"client1", "client2"}

    def test_find_in_should_fallback_to_best_s_clients_when_none_qualify(self):
        """When no clients meet CB threshold, select best s clients."""
        # Arrange
        manager = ClusterManager(adapter=Mock(), logger=Mock(), s=2, th_del=2)
        manager.adapter.get_attr_value = MagicMock(return_value={
            "clients": [
                {"id": "client1", "loss": 0.8},
                {"id": "client2", "loss": 0.9},
                {"id": "client3", "loss": 0.7}
            ]
        })
        cluster_data = {
            "CB": 0.5,  # All clients above threshold
            "clients": ["client1", "client2", "client3"]
        }

        # Act
        result = manager.find_in(cluster_data)

        # Assert
        assert len(result) == 2
        assert "client3" in result  # Lowest loss
        assert "client1" in result  # Second lowest
```

**Narration:**
> "In 10 seconds it generated tests with:
> - Arrange-Act-Assert pattern
> - Appropriate mocking
> - Edge cases included (fallback behavior)
> - Descriptive names
>
> This saves me 30-45 minutes of writing tests manually."

### 6C: Model Switching (/haiku, /sonnet, /opus)

**Action:**
Show response difference between models for the same task.

**Prompt 1 (with Haiku):**
```
/haiku
Summarize in 1 paragraph what the ClusterManager class does
```

**Expected result (fast, concise):**
```
ClusterManager manages clusters and client assignments in AICFL.
Implements delete_phase logic with thresholds, coordinates between
combiners, and persists state in Redis via adapter.
```

**Prompt 2 (with Opus):**
```
/opus
What design patterns does ClusterManager use and what are their trade-offs?
```

**Expected result (deep, analytical):**
```
ClusterManager implements several patterns:

1. **Repository Pattern** (adapter)
   - Pro: Abstracts persistence, facilitates testing
   - Con: Indirection overhead, requires synchronization

2. **Coordinator Pattern** (prime combiner)
   - Pro: Prevents race conditions in distributed operations
   - Con: Single point of failure, coordination latency

3. **Threshold-based State Machine** (DF/th_del)
   - Pro: Tolerance to transients, avoids flapping
   - Con: Delays in response to real changes

The main trade-offs are consistency vs performance...
```

**Narration:**
> "Haiku ($0.001 per 1k tokens) for quick answers.
> Opus ($0.075 per 1k tokens) for deep analysis.
> This saves me 50-70% in API costs."

---

## 🎬 DEMO 7: Plan Mode (7 min)

### Setup
- Have a complex feature prepared (or use fictional example)

### Script

**Narration:**
> "For complex changes, I use Plan Mode. Claude explores the code,
> designs a solution, and asks for approval BEFORE writing anything."

**Prompt (copy-paste):**
```
I want to add an automatic backup mechanism before each
delete_phase(), to be able to restore clusters deleted by mistake.

Requirements:
- Backup must include: cluster data, client list, model checkpoints
- Format: JSON with timestamp
- Storage: same Redis that the adapter uses
- Restore command: /restore [timestamp]

Use Plan Mode to design this feature.
```

**Expected result:**

Claude should:
1. Enter Plan Mode automatically (or use `EnterPlanMode` tool)
2. Read relevant files: `cluster_manager.py`, `adapter.py`
3. Propose architecture:

```markdown
# Implementation Plan: Cluster Deletion Backup System

## 1. Analysis
- Current state: delete_phase() is irreversible (line 147)
- Storage: Redis via adapter (FEDn v1.0 pattern)
- Scope: ~150 lines of new code + modifications

## 2. Proposed Architecture

### New Components:
**A. BackupManager class** (new file: `backup_manager.py`)
- `create_backup()`: serialize cluster state
- `list_backups()`: query available backups
- `restore_backup(timestamp)`: deserialize and apply state

**B. Integration points:**
- `delete_phase()`: call backup BEFORE proposing deletions
- `adapter.py`: add methods `save_backup()`, `get_backup()`

### Data Structure:
```python
backup = {
    "timestamp": "2026-01-12T10:30:00Z",
    "clusters": [...],  # from cluster_manager
    "clients": [...],
    "cluster_data": {...},  # individual cluster states
    "models": {...}  # refs to model checkpoints
}
```

## 3. Implementation Steps

### Step 1: BackupManager skeleton
- Create `server/core/backup_manager.py`
- Implement serialization logic
- Unit tests for backup/restore

### Step 2: Adapter integration
- Add `save_backup()` to FEDnAdapter
- Add `get_backup()`, `list_backups()`
- Use same Redis client

### Step 3: ClusterManager integration
- Modify `delete_phase()` line 147
- Add try/catch for backup failures
- Log backup operations

### Step 4: Restore command
- Add custom command `.claude/commands/restore.md`
- Implement restore logic
- Add safety checks (confirm dialog)

### Step 5: Testing
- Integration test: backup → delete → restore
- Edge cases: concurrent backups, corrupted data
- Performance test: backup size/time

## 4. Files to Modify
- `server/core/cluster_manager.py` (+15 lines)
- `server/core/adapter.py` (+30 lines)
- NEW: `server/core/backup_manager.py` (~100 lines)
- NEW: `tests/test_backup_manager.py` (~80 lines)

## 5. Risk Assessment
🔴 **Risks:**
- Backup overhead may slow delete_phase (~100-200ms)
- Redis storage growth (mitigation: TTL on old backups)
- Race condition if backup happens during cluster update

🟢 **Mitigations:**
- Async backup (non-blocking)
- Auto-cleanup backups older than 7 days
- Lock cluster state during backup creation

## 6. Estimated Effort
- Implementation: ~2-3 hours
- Testing: ~1 hour
- Documentation: ~30 min

---

**Ready to proceed with this plan?**
Options:
A) Yes, implement as proposed
B) Modify the approach (specify changes)
C) Show me alternative architectures
```

**Narration after:**
> "This is INCREDIBLE. Claude:
> 1. Understood my existing codebase
> 2. Proposed an architecture coherent with my patterns
> 3. Identified risks I hadn't thought of
> 4. Gave me an effort estimate
> 5. And all BEFORE writing a line of code
>
> If I started coding directly, I'd probably change
> approach 2-3 times. This saves me hours of refactoring."

**Final action:**
```
Claude: Proceed with the plan?
You: "A) Yes, implement as proposed"
```

Claude will start implementing, file by file, consulting you on ambiguous decisions.

---

## 🎬 DEMO 8: .claudeignore Optimization (3 min)

### Setup
- Have a project with many files
- Show token usage BEFORE and AFTER

### Script

**Narration:**
> "A common mistake is letting Claude read EVERYTHING. This costs money
> and makes searches slow. I'll show you the difference."

**BEFORE (without .claudeignore):**

**Prompt:**
```
/memory
```

**Result:**
```
Indexed files: 1,247
Total size: 45 MB
Includes:
- __pycache__/ (327 files) ← ❌ unnecessary
- .venv/ (892 files) ← ❌ unnecessary
- data/ (18 files, 30 MB) ← ❌ unnecessary
- Actual source: 28 files
```

**Action:**
Create `.claudeignore`:
```
__pycache__/
*.pyc
.venv/
data/
*.csv
*.log
```

**AFTER (with .claudeignore):**

**Prompt:**
```
/memory
```

**Result:**
```
Indexed files: 28
Total size: 1.2 MB
All relevant source code ✅
```

**Narration:**
> "I went from 45 MB to 1.2 MB. That's:
> - 97% fewer tokens
> - 10x faster searches
> - ~$15-20/month savings
>
> Configuring .claudeignore takes 2 minutes. It's the best
> cost/benefit optimization you can do."

---

## 🎬 DEMO 9: Error Recovery (3 min)

### Setup
- Prepare prompt that will cause intentional error

### Script

**Narration:**
> "What if Claude makes a mistake? I'll show you how to iterate."

**Initial prompt (intentionally vague):**
```
Improve ClusterManager performance
```

**Expected result (bad):**
Claude makes generic changes without understanding real context.

**Narration:**
> "This is wrong. Claude doesn't know WHAT to optimize. I'll iterate."

**Prompt 2 (specific):**
```
Wait, undo those changes.

What I really need is to optimize the N+1 query problem
in _execute_deletion() lines 250-260.

Instead of reading cluster_data individually in the loop,
batch-fetch all clusters at once.
```

**Expected result (good):**
```python
# BEFORE (N+1 queries):
for cluster_id in all_clusters:
    cluster_data = self.adapter.get_attr_value(
        self.adapter.prime_combiner,
        f"cluster_manager_{cluster_id}"
    )
    # process...

# AFTER (1 query):
cluster_ids_keys = [f"cluster_manager_{cid}" for cid in all_clusters]
all_cluster_data = self.adapter.get_batch_attr_values(
    self.adapter.prime_combiner,
    cluster_ids_keys
)
clusters_by_id = dict(zip(all_clusters, all_cluster_data))

for cluster_id in all_clusters:
    cluster_data = clusters_by_id[cluster_id]
    # process...
```

**Narration:**
> "Key point: Iteration is NORMAL. Don't expect perfection
> on the first prompt. Claude is a collaborative tool,
> not magic. You're still the domain experts."

---

## 🎯 TIPS FOR RUNNING DEMOS

### Before each demo:
1. ✅ Have the file/code already open
2. ✅ Pre-written prompt in notes (fast copy-paste)
3. ✅ Clear history with `/clear` if context changes
4. ✅ Zoom to Claude panel (must be readable)

### During demos:
1. 🗣️ Narrate WHAT you're doing WHILE doing it
2. 👁️ Pause when Claude uses tools (explain what tool it is)
3. 📊 Highlight line numbers when Claude mentions them
4. ⏸️ Pause after each result for questions

### If something fails:
1. 🆘 Have backup demo ready (screenshot of result)
2. 🔄 Explain that API can be slow sometimes
3. 💬 Use the time to explain concepts
4. 📹 Remind there's a recording to review later

### Timing:
- ⏱️ Each demo should be 3-7 minutes MAX
- ⏱️ Leave 2-3 min buffer between demos for Q&A
- ⏱️ If running late, skip Demo 8 or 9 (less critical)

---

## 📋 PRE-DEMO CHECKLIST

**15 minutes before:**
- [ ] Claude Code open and working
- [ ] AICFL project loaded
- [ ] History clean (`/clear`)
- [ ] Custom commands configured and tested
- [ ] .claudeignore configured
- [ ] Git clean (no uncommitted changes) for Demo 5
- [ ] Stable Internet connection
- [ ] API key with sufficient credits ($5 minimum)
- [ ] Screen sharing configured
- [ ] Zoom to Claude panel (readable)
- [ ] Terminal visible
- [ ] Notifications muted
- [ ] This script open on secondary screen

**Copy-paste prompts ready for:**
- [ ] Demo 1: Exploration
- [ ] Demo 3: Debugging
- [ ] Demo 4: Editing
- [ ] Demo 5: Git
- [ ] Demo 7: Plan Mode

---

**Success with your demos! 🎬**
