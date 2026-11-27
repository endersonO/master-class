# Post Master Class - Follow-up and Materials

---

## 📧 Email Template - After Class

**Subject:** Master Class Claude Code - Materials, Recording and Next Steps 🎓

---

Hello team,

Thanks for participating in the Claude Code master class! It was great to see the level of engagement and the questions you asked.

## 📹 Recording and Materials

All materials are available at: **[LINK TO REPO]**

### Includes:
1. **Complete recording** of the session (60 min)
2. **[CHEATSHEET.md](CHEATSHEET.md)** - Quick reference of commands and tips
3. **Custom Commands** - 8 commands ready to copy to your project
4. **[.claudeignore](.claudeignore)** - Optimized template
5. **[LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md)** - Scripts of all demos
6. **Slides** - Complete presentation in PDF

---

## ✅ Post-Class Homework (This Week)

To consolidate what you learned, complete these 4 steps:

### 1. Basic Setup (30 min)
```bash
# Copy custom commands to your project
cp -r .claude/commands ~/your-project/.claude/

# Configure .claudeignore
cp .claudeignore ~/your-project/

# Test the commands
/model  # See available models
/memory # See what Claude indexed
```

### 2. First Real Use (1 hour)
Choose ONE of these tasks:
- [ ] Code review of your most recent PR (use `/review`)
- [ ] Generate tests for 1 module without coverage (use `/test`)
- [ ] Document 1 complex function (use `/doc`)
- [ ] Debug 1 bug from your backlog (use `/debug`)

**Share your experience** in #claude-code-learnings

### 3. Optimization (15 min)
Measure the impact of `.claudeignore`:

**Before:**
```bash
# See indexed files
/memory
# Note: "Total files: X, Size: Y MB"
```

**After configuring .claudeignore:**
```bash
/clear  # Clear cache
/memory
# Note: "Total files: X, Size: Y MB"
```

**Goal:** Reduce at least 50% of files/size

### 4. Model Selection Practice (30 min)
Try the same task with 3 models:

**Task:** "Explain what [file.py] does and suggest 3 improvements"

```bash
/haiku
[paste task]
# Note: time, quality, cost

/sonnet
[paste task]
# Note: time, quality, cost

/opus
[paste task]
# Note: time, quality, cost
```

**Share results** on Slack: Which model would you choose for what?

---

## 📊 Feedback Survey (2 minutes)

Please complete this brief survey: **[LINK TO GOOGLE FORM]**

Questions:
1. How useful was the class? (1-5)
2. What topic would you like to dive deeper into?
3. Will you use Claude Code in your work? (Yes/No/Maybe)
4. What would you add/remove from the class?
5. (Optional) Specific use case you need help with

---

## 🎯 Success Metrics - Checklist

Check if you can do this now (after class):

**Basic:**
- [ ] Open Claude Code in VSCode
- [ ] Use `/model`, `/clear`, `/memory`
- [ ] Make a simple edit with Claude
- [ ] Create 1 commit with Claude

**Intermediate:**
- [ ] Configure 3+ custom commands
- [ ] Use `.claudeignore` effectively
- [ ] Select appropriate model for each task
- [ ] Use `/review` or `/test` on real code

**Advanced:**
- [ ] Use Plan Mode for complex feature
- [ ] Iterate with Claude when something goes wrong
- [ ] Measure and optimize API costs
- [ ] Teach Claude Code to a colleague

If you completed all "Basic" → Success! ✅
If you completed "Intermediate" → Excellent! 🌟
If you completed "Advanced" → Rockstar! 🚀

---

## 💡 Next Sessions (Optional)

Based on feedback, I'm considering:

**Session 2: Advanced Claude Code (1 hour)**
- Custom agents and workflows
- CI/CD integration
- Team collaboration patterns
- Debugging complex cases

**Session 3: Stack-Specific Best Practices (30 min each)**
- Claude Code for Python/Django
- Claude Code for React/TypeScript
- Claude Code for Go/Kubernetes
- [Other stack based on interest]

**Office Hours: Open Q&A (30 min weekly)**
- Bring your real problems
- Live debugging sessions
- Collaborative code review

Interested? Vote at: **[LINK TO POLL]**

---

## 🆘 Ongoing Support

### I have a question...

**Quick questions:**
- Slack: #claude-code-help
- Typical response: <2 hours

**Complex problems:**
- Email: [your-email]
- Let's schedule 15-min call: [CALENDLY LINK]

**Bugs or issues:**
- Official GitHub: https://github.com/anthropics/claude-code/issues
- Our internal repo: [LINK]

---

## 📚 Additional Resources

### To continue learning:

**Official Documentation:**
- Intro to Claude: https://docs.anthropic.com/claude/docs/intro-to-claude
- Tool Use: https://docs.anthropic.com/claude/docs/tool-use
- Best Practices: https://docs.anthropic.com/claude/docs/claude-code-best-practices

**Anthropic Cookbook (code examples):**
- https://github.com/anthropics/anthropic-cookbook
- Especially useful: "embeddings", "tool-use", "multimodal"

**Community:**
- Anthropic Discord: discord.gg/anthropic
- Reddit: r/ClaudeAI
- Twitter: @AnthropicAI

**Blogs/Articles:**
- Anthropic Blog: https://www.anthropic.com/news
- Simon Willison (excellent content): https://simonwillison.net/tags/claude/

---

## 🎓 Bonus Exercises (For the Curious)

### Exercise 1: Advanced Custom Command
Create a `/refactor-safe` command that:
1. Reads selected code
2. Finds all places where it's used (grep)
3. Proposes refactor
4. Lists files that will need changes
5. Asks for confirmation before proceeding

**Template:**
```markdown
---
model: claude-sonnet-4-5-20250929
---

# Safe Refactor Command

1. Analyze selected code
2. Search all references (use Grep tool)
3. Propose refactoring maintaining public API
4. List impacted files with specific lines
5. Ask for explicit confirmation before changing

IMPORTANT: Don't make changes without user confirmation.
```

### Exercise 2: Cost Tracking
Create a script that tracks how much you spend on API:

```python
# track_claude_costs.py
import json
from datetime import datetime

def log_usage(model, input_tokens, output_tokens):
    costs = {
        "opus-4.5": {"input": 0.015, "output": 0.075},
        "sonnet-3.5": {"input": 0.003, "output": 0.015},
        "haiku": {"input": 0.001, "output": 0.005}
    }

    cost = (
        (input_tokens / 1000) * costs[model]["input"] +
        (output_tokens / 1000) * costs[model]["output"]
    )

    # Log to file
    with open("claude_usage.json", "a") as f:
        json.dump({
            "timestamp": datetime.now().isoformat(),
            "model": model,
            "tokens": {"input": input_tokens, "output": output_tokens},
            "cost": cost
        }, f)
        f.write("\n")

    print(f"Cost: ${cost:.4f}")

# Usage:
# log_usage("sonnet-3.5", input_tokens=1500, output_tokens=800)
```

### Exercise 3: Team Workflow
Document your team workflow with Claude:
1. Who uses what commands?
2. What files do they ignore?
3. What models for what tasks?
4. How do they coordinate on PRs?

Share in: #claude-code-workflows

---

## 📈 Impact Tracking (1 month later)

In 1 month I'll ask for these metrics (optional but useful):

**Productivity:**
- [ ] Dev time reduced? (estimate %)
- [ ] Bugs found by Claude vs manual?
- [ ] Test coverage increased?

**Costs:**
- [ ] Monthly API spend ($)
- [ ] Compared to time saved (worth it?)

**Adoption:**
- [ ] How many on team use it regularly?
- [ ] Which commands are most popular?

**Feedback:**
- [ ] What worked better than expected?
- [ ] What was disappointing?
- [ ] What would you add?

---

## 🎉 Certificate (Symbolic)

For completing the master class and homework, you'll receive:

**Digital Certificate: "Claude Code Practitioner"**
- Includes: name, date, skills learned
- Can add to LinkedIn
- Shareable link: [LINK]

To obtain it:
1. Complete the 4 "This Week" tasks
2. Share 1 real use case on Slack
3. Fill out feedback survey

---

## 💬 Final Thoughts

**Claude Code is NOT:**
- ❌ Magic that solves everything
- ❌ Replacement for your expertise
- ❌ Perfect on first try

**Claude Code IS:**
- ✅ Amplifier of your productivity
- ✅ Mentor available 24/7
- ✅ Explorer of unknown codebases
- ✅ Fast boilerplate generator
- ✅ Tireless pair programmer

**The key:** Use it as a tool, not as a crutch. You're still responsible for the final code.

---

## 📅 Suggested Calendar

**This week:**
- Complete 4 basic tasks
- Configure custom commands

**Week 2:**
- Use Claude on 1 real feature
- Measure impact vs previous workflow

**Week 3:**
- Optimize .claudeignore
- Experiment with model selection

**Week 4:**
- Teach 1 colleague
- Document team best practices

**Month 2:**
- Established workflow
- Impact metrics documented

---

## 🙏 Acknowledgments

Thanks for:
- Your attention during class
- The smart questions you asked
- Your openness to trying new tools
- The time invested in learning

I hope Claude Code becomes an essential part of your toolkit, as it is of mine.

**Happy coding!** 🚀

[Your Name]
[Your Title]

---

P.S. If you find a particularly interesting use case or brilliant custom command, please share it. I'll add the best ones to the team's official repo.

P.P.S. Remember: the first time you use Claude Code will be a bit weird. The third time will feel natural. The tenth time you won't be able to imagine how you worked without it.

---

**Quick Links:**
- Materials repository: [LINK]
- Recording: [LINK]
- Survey: [LINK]
- Slack #claude-code-help: [LINK]
- Office Hours: [CALENDLY LINK]
