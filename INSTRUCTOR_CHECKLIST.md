# Master Class Instructor Checklist ✅

Print or have on secondary screen during class.

---

## 📅 1 WEEK BEFORE

- [ ] Send [PRE_CLASS_EMAIL.md](PRE_CLASS_EMAIL.md) to all attendees
- [ ] Create calendar event with:
  - Zoom/Meet link
  - Link to materials repository
  - Reminder 1 day before
- [ ] Create Slack/Discord channel: #claude-code-masterclass
- [ ] Prepare Google Form for post-class feedback

---

## 📅 3 DAYS BEFORE

- [ ] Create slides based on [SLIDES_OUTLINE.md](SLIDES_OUTLINE.md)
- [ ] Review complete [MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md)
- [ ] Practice main demos (at least 2-3 and 6-7)
- [ ] Verify custom commands work
- [ ] Prepare example project (AICFL or similar)

---

## 📅 1 DAY BEFORE

- [ ] Send reminder with:
  - Session link
  - Preparation checklist
  - Link to cheat sheet
- [ ] Review questions on Slack (if any)
- [ ] Test screen sharing + audio on Zoom/Meet
- [ ] Download backup slides (in case internet fails)

---

## 🌅 CLASS DAY - MORNING

- [ ] Review [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md)
- [ ] Copy important prompts to notes document
- [ ] Mental dry-run of the 3 main demos
- [ ] Verify you have $5+ API credits
- [ ] Charge laptop battery 100%

---

## ⏰ 30 MINUTES BEFORE

### Technical Setup

**VSCode:**
- [ ] Claude Code open and working
- [ ] AICFL (or demo) project loaded
- [ ] Clean history: `/clear` executed
- [ ] Custom commands configured in `.claude/commands/`
- [ ] `.claudeignore` configured
- [ ] Claude panel visible with good zoom
- [ ] Integrated terminal visible

**Git:**
- [ ] Clean directory: `git status` without pending changes
- [ ] New branch for demos: `git checkout -b demo-masterclass`
- [ ] Initial commit made in case you need reset

**System:**
- [ ] Close unnecessary apps
- [ ] Mute notifications (Do Not Disturb)
- [ ] Close email/Slack/messages
- [ ] Stable WiFi (ethernet cable if possible)
- [ ] Charged battery + plugged in

### Presentation

- [ ] Zoom/Meet open 15 min before
- [ ] Screen sharing tested (share window, not entire screen)
- [ ] Audio tested (microphone + speakers)
- [ ] Camera working (optional)
- [ ] Recording configured (record in cloud)

### Materials

- [ ] Slides open on main screen
- [ ] [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) on secondary screen
- [ ] [CHEATSHEET.md](CHEATSHEET.md) open (in case asked)
- [ ] Copy-paste prompts ready in notes document
- [ ] Backup screenshots of each demo (in case API fails)

### Final Verifications

- [ ] Valid API key: execute `/memory` in Claude
- [ ] Custom commands work: test `/review`
- [ ] Git works: execute `git status`
- [ ] Screen sharing readable: Claude panel text is clear
- [ ] Correct time: synchronized to start on time

---

## 🎬 DURING CLASS (60 min)

### Introduction (10 min)

- [ ] ⏱️ 0:00 - Welcome and personal introduction
- [ ] ⏱️ 0:02 - Class objective (not repeating tutorial)
- [ ] ⏱️ 0:04 - Quick poll: Who has used Claude Code?
- [ ] ⏱️ 0:05 - Claude Web vs Claude Code (comparison table)
- [ ] ⏱️ 0:07 - Your real case: AICFL project (show complexity)
- [ ] ⏱️ 0:09 - Golden rule: "Claude reads before writing"
- [ ] ⏱️ 0:10 - Preview agenda

**Pause for quick questions**

---

### Basic Flow (15 min)

- [ ] ⏱️ 0:10 - Demo 1: Code exploration (5 min)
  - Prompt: "Analyze cluster_manager.py..."
  - Show tools Claude uses (Read, Grep)
  - Highlight clickable references

- [ ] ⏱️ 0:15 - Essential commands (3 min)
  - Execute `/help`, `/model`, `/memory`
  - Explain when to use each

- [ ] ⏱️ 0:18 - Demo 4: Collaborative editing (5 min)
  - Select code
  - Prompt: "Improve this comment..."
  - Show Read → Edit workflow
  - Verify with `git diff`

- [ ] ⏱️ 0:23 - Demo 5: Git integration (5 min)
  - Prompt: "Create a commit of this change"
  - Observe Claude's analysis
  - Show resulting commit message

- [ ] ⏱️ 0:25 - Buffer for questions (2 min)

**Checkpoint: Does everyone understand basic flow?**

---

### Advanced Features (20 min)

- [ ] ⏱️ 0:27 - Intro custom commands (2 min)
  - Show `.claude/commands/` structure
  - "They're like specialized assistants"

- [ ] ⏱️ 0:29 - Demo 2: /review (3 min)
  - Select complex method
  - Execute `/review`
  - Highlight bugs found
  - Obvious ROI

- [ ] ⏱️ 0:32 - Demo 6B: /test (2 min)
  - Select function
  - Execute `/test`
  - Show generated tests

- [ ] ⏱️ 0:34 - Demo 6C: Model switching (3 min)
  - Same prompt with Haiku, Sonnet, Opus
  - Compare quality and cost
  - Decision table

- [ ] ⏱️ 0:37 - Demo 7: Plan Mode (7 min)
  - Prompt: "Design backup system..."
  - Show Claude's exploration
  - Highlight detailed plan BEFORE coding
  - Key point: saves refactorings

- [ ] ⏱️ 0:44 - Demo 8: .claudeignore (3 min)
  - Show `/memory` before
  - Configure .claudeignore
  - Show `/memory` after
  - Highlight cost savings

**Pause for questions (2-3 min)**

---

### Tips and Troubleshooting (10 min)

- [ ] ⏱️ 0:47 - Context comments (1 min)
  - Example: `# @claude: this function is critical`

- [ ] ⏱️ 0:48 - Top 5 common problems (3 min)
  - Wrong file → selection
  - Can't find function → `/memory`
  - Broken indentation → specify spaces
  - Too verbose → custom commands
  - How to undo → git/Cmd+Z

- [ ] ⏱️ 0:51 - Demo 3: Debugging (if time allows) (4 min)
  - Prompt: race condition bug
  - Show Claude's investigation
  - Highlight pair programming feeling

- [ ] ⏱️ 0:55 - Quick FAQ (2 min)
  - Cost
  - Security
  - Offline
  - vs Copilot

---

### Closing (5 min)

- [ ] ⏱️ 0:57 - Complete real case (2 min)
  - AICFL bug resolved
  - Before/after with times

- [ ] ⏱️ 0:59 - Resources and next steps (1 min)
  - Link to repo
  - Week's homework
  - Office hours

- [ ] ⏱️ 1:00 - Top 5 takeaways (30 sec)
  - Reads before writing
  - Custom commands
  - Model selection
  - .claudeignore
  - Iteration is normal

- [ ] ⏱️ 1:00 - Open Q&A (until questions run out)

---

## 🚨 Contingencies

### If Claude API is slow/down:
- [ ] Use backup screenshots
- [ ] Explain theoretical process
- [ ] More time for Q&A
- [ ] Offer 1-on-1 demo later

### If running late (more than 5 min):
- [ ] Skip Demo 8 (.claudeignore) - mention in slides
- [ ] Skip Demo 3 (debugging) - share script
- [ ] Speed up FAQ - share cheat sheet
- [ ] Reduce buffer between sections

### If running early (more than 5 min left):
- [ ] Extra demo: Multi-file refactoring
- [ ] Extended Q&A
- [ ] Team-specific use cases
- [ ] Tour through Anthropic docs

### If there's a question you don't know:
- [ ] Admit you don't know (it's okay!)
- [ ] "Excellent question, I'll research it and respond on Slack"
- [ ] Note for follow-up
- [ ] Move forward

---

## 📊 AFTER CLASS

### Immediately (5 min)

- [ ] Stop recording
- [ ] Save question chat
- [ ] Note feedback received live
- [ ] Thank attendees

### Same Day (30 min)

- [ ] Upload recording (YouTube/Drive)
- [ ] Send [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md)
- [ ] Share link to materials
- [ ] Post Google Form for feedback

### Next 3 Days

- [ ] Answer questions on Slack
- [ ] Consolidate survey feedback
- [ ] Update materials based on feedback
- [ ] Prepare office hours (if offered)

### 1 Week Later

- [ ] Send homework reminder
- [ ] Review who completed exercises
- [ ] Share best practices discovered by team
- [ ] Plan advanced session (if there's interest)

### 1 Month Later

- [ ] Request impact metrics
- [ ] Team success stories
- [ ] Identify power users for future trainings
- [ ] Document actual ROI

---

## 📈 Session Success Metrics

After finishing, evaluate:

**Engagement:**
- [ ] 80%+ attendees with camera on (if applicable)
- [ ] 5+ quality questions during session
- [ ] No attendees left early
- [ ] Active chat with comments/reactions

**Technical:**
- [ ] All demos worked (or contingencies handled)
- [ ] Timing: ±5 min from planned
- [ ] Audio/video without major technical issues
- [ ] Successful recording

**Follow-up:**
- [ ] Feedback survey: 70%+ responses
- [ ] Average rating: ≥4/5
- [ ] 50%+ complete week's homework
- [ ] 3+ use cases shared on Slack

---

## 💡 Presentation Tips

**During demos:**
- 🗣️ Narrate out loud WHAT you're doing
- 👁️ Pause when Claude uses tools (explain tool)
- 📊 Highlight line numbers in results
- ⏸️ Pause after each result for assimilation
- ❓ "Any questions so far?" every 10 min

**Energy management:**
- ☕ Have water/coffee visible
- 💪 Stand up occasionally (more energy)
- 😊 Smile (it's heard in voice)
- 🎭 Vary tone to maintain attention
- 🎉 Celebrate when something works well

**Body language (if camera on):**
- 👀 Look directly at camera
- 👐 Use hands to emphasize points
- 😌 Deep breath before starting
- 🙌 Nod when attendees speak

---

## 🎬 Key Phrases to Use

**Openings:**
- "Perfect, let's see something interesting..."
- "This is my favorite demo because..."
- "Notice how Claude..."
- "This saves me X hours every week..."

**Transitions:**
- "Let's move to something more advanced..."
- "Now, the most useful part..."
- "Time for questions before continuing..."
- "Everyone following so far? ✋"

**When something fails:**
- "Interesting, the API is slow today..."
- "No problem, I have a backup..."
- "Let's take advantage of this to explain..."
- "This is real, not everything always works perfectly..."

**Closings:**
- "The key point here is..."
- "Remember that..."
- "The most important thing in this section..."
- "Questions about this?"

---

## ✅ Final Checklist - 5 Min Before

**Take 3 deep breaths** 🧘

- [ ] Water/coffee within reach
- [ ] Phone in airplane mode
- [ ] Recording ON
- [ ] Screen sharing ON
- [ ] Audio confirmed
- [ ] [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) visible
- [ ] Timer/clock visible
- [ ] High energy
- [ ] Smile

---

## 🎯 Remember

✨ **You are the expert.** You've used Claude Code on real projects.

✨ **It's OK not to know everything.** Admit it and move forward.

✨ **Practice matters more than perfection.** Your real demos > theory.

✨ **The audience wants to learn.** They're on your side.

✨ **Have fun.** Your enthusiasm is contagious.

---

## 🚀 LET'S GO!

**You've got this. You're going to give an incredible master class.** 🎓

**Last check:** Recording ON? ✅

**Start when ready!** 🎬
