# Quick Start - Master Class Claude Code

## 🚀 Get Started in 5 Minutes

### If You're TEACHING the Class:
1. Read [MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md) completely (15 min)
2. Create slides based on [SLIDES_OUTLINE.md](SLIDES_OUTLINE.md)
3. Practice demos with [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md)
4. Send [PRE_CLASS_EMAIL.md](PRE_CLASS_EMAIL.md) 1 week before
5. After class: send [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md)

### If You're TAKING the Class:
1. Install Claude Code in VSCode
2. Configure API key (https://console.anthropic.com)
3. Add $5-10 USD in credits
4. Read [CHEATSHEET.md](CHEATSHEET.md) as quick reference

---

## 📁 Repository Structure

```
masterclass-demo/
│
├── README.md                    # Complete project overview
├── QUICK_START.md              # This file (start here!)
│
├── 📚 INSTRUCTOR MATERIALS:
│   ├── MASTERCLASS_GUIDE.md    # Detailed guide (60 min, with timings)
│   ├── SLIDES_OUTLINE.md       # 20-slide template
│   ├── LIVE_DEMO_SCRIPT.md     # Demo scripts with copy-paste prompts
│   ├── PRE_CLASS_EMAIL.md      # Email to send 1 week before
│   └── POST_CLASS_FOLLOWUP.md  # Post-class email with tasks
│
├── 📋 STUDENT MATERIALS:
│   ├── CHEATSHEET.md           # Quick reference (commands, tips)
│   └── .claudeignore           # Template of files to ignore
│
└── 🛠️ CONFIGURATION:
    └── .claude/commands/        # 5 ready-to-use custom commands
        ├── review.md           # Automatic code review
        ├── debug.md            # Debugging helper
        ├── doc.md              # Documentation generation
        ├── explain.md          # Teaching mode
        └── test.md             # Test generation
```

---

## ⏱️ Estimated Times

### Instructor Preparation:
- First time teaching class: **3-4 hours**
  - Reading materials: 1 hour
  - Creating slides: 1 hour
  - Practicing demos: 1-2 hours

- Subsequent classes: **1 hour** (review only)

### Student Preparation:
- Basic setup: **15-20 minutes**
- Optional reading: **25 minutes**

---

## 🎯 Learning Objectives

By the end of the master class, students will be able to:

**Basic Level (Everyone):**
- ✅ Use Claude Code in VSCode
- ✅ Essential commands (`/model`, `/clear`, `/memory`)
- ✅ Make simple edits with Claude
- ✅ Create commits with Claude

**Intermediate Level (80%):**
- ✅ Configure custom commands
- ✅ Use `.claudeignore` effectively
- ✅ Select appropriate model (Opus/Sonnet/Haiku)
- ✅ Automatic code reviews

**Advanced Level (30%):**
- ✅ Plan Mode for complex features
- ✅ Iterate effectively with Claude
- ✅ Optimize API costs
- ✅ Teach Claude Code to others

---

## 💡 Top 5 Takeaways

1. **"Claude ALWAYS reads before writing"**
   - Best practice #1 for correct edits

2. **Custom commands = productivity multipliers**
   - 8 commands can cover 80% of your use cases

3. **Model selection = 50-70% cost savings**
   - Haiku for simple tasks, Sonnet for day-to-day, Opus for architecture

4. **`.claudeignore` is not optional**
   - Reduces tokens 40-60%, speeds up searches 10x

5. **Iteration is normal**
   - Don't expect perfection on first try, Claude is collaborative

---

## 🎬 Featured Demos

The most impactful demos (prioritize if short on time):

1. **Demo 2: Automatic Code Review** (5 min)
   - Detects bugs humans miss
   - Most obvious ROI

2. **Demo 3: Interactive Debugging** (7 min)
   - Shows Claude's "thinking"
   - Very impressive for technical audience

3. **Demo 5: Git Integration** (5 min)
   - Immediate use cases
   - Every developer uses git

4. **Demo 6: Custom Commands** (5 min)
   - The "secret" of power users
   - Easy to replicate

5. **Demo 7: Plan Mode** (7 min)
   - For complex problems
   - Differentiator vs other tools

---

## 📊 Success Metrics

### For Instructor:
- [ ] 80%+ of attendees complete setup during class
- [ ] 5+ quality questions during session
- [ ] Average feedback ≥4/5
- [ ] 50%+ complete post-class homework

### For Students:
- [ ] Can use Claude Code independently
- [ ] Configured ≥3 custom commands
- [ ] Used Claude on 1 real task
- [ ] Would recommend the tool to colleagues

---

## 🆘 Quick Troubleshooting

### Problem: Claude Code doesn't respond
**Solution:**
1. Verify API key: Settings → Extensions → Claude Code
2. Check credits: https://console.anthropic.com
3. See logs: Output panel → Claude Code

### Problem: Incorrect edits
**Solution:**
1. Select specific code before prompt
2. Mention full path: `in server/core/file.py`
3. Ask Claude to redo with more context

### Problem: Too expensive
**Solution:**
1. Configure `.claudeignore` aggressively
2. Use Haiku for simple tasks
3. `/clear` to clear unnecessary context

---

## 📚 Key Resources

**During Class:**
- [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) - Exact prompts to copy
- [CHEATSHEET.md](CHEATSHEET.md) - Quick reference

**After Class:**
- [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md) - Tasks and exercises
- https://docs.anthropic.com/claude/docs - Official docs

**Ongoing Support:**
- Discord: discord.gg/anthropic
- GitHub: https://github.com/anthropics/claude-code

---

## ✅ Pre-Flight Checklist

### 30 Minutes Before Class:

**Technical Setup:**
- [ ] Claude Code open and working
- [ ] Example project loaded (AICFL or similar)
- [ ] Custom commands configured and tested
- [ ] Git clean (no uncommitted changes)
- [ ] API key with credits ($5+ minimum)

**Presentation:**
- [ ] Screen sharing configured
- [ ] Zoom to Claude panel (readable)
- [ ] Terminal visible
- [ ] Notifications muted
- [ ] Slides open

**Materials:**
- [ ] [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) on secondary screen
- [ ] Copy-paste prompts ready
- [ ] Backup screenshots in case API fails

---

## 🎓 Certification (Optional)

Can offer symbolic "certificate" if they complete:
1. ✅ Full class attendance
2. ✅ 4 post-class tasks completed
3. ✅ 1 real use case shared
4. ✅ Feedback survey

**Template:** See [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md)

---

## 💰 Cost-Benefit Analysis

### Investment:
- Instructor preparation: 3-4 hours (first time)
- Class time: 1 hour
- Student setup: 15-20 min
- API credits for practice: $5-10

### Expected Return (per student):
- Development time: -30 to -60% on specific tasks
- Bugs found: +40% before production
- Test coverage: +20-30%
- Documentation: From 0 to complete in minutes

**Estimated ROI:** Positive after 1-2 weeks of use

---

## 🔄 Continuous Improvement

After each class:
1. Collect feedback (survey)
2. Update materials based on FAQ
3. Add demos of team-specific use cases
4. Measure real impact (productivity metrics)

**Contribute back:**
- Share useful custom commands
- Document interesting use cases
- Report bugs/issues found

---

## 📞 Contact and Support

**To use these materials:**
- License: MIT (use freely)
- Credit appreciated but not mandatory
- Contributions welcome via PR

**Questions about the material:**
- GitHub Issues: [link-to-repo]/issues
- Email: [your-email]

---

## 🚀 Let's Go!

You have everything you need to give a successful master class.

**Next step:**
→ If teaching class: Open [MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md)
→ If taking it: Open [CHEATSHEET.md](CHEATSHEET.md)

**Good luck! 🎯**
