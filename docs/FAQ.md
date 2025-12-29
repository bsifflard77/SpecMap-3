# SpecMap FAQ

Common questions and answers about using SpecMap.

---

## General

### What is SpecMap?

SpecMap is a lightweight project management framework for AI-assisted development. It provides structure for specifications, progress tracking, and context recovery when working with AI coding assistants.

### Why do I need SpecMap?

AI assistants lose context between sessions, after hitting token limits, or when switching chats. SpecMap's save file approach means any AI can pick up exactly where the last one left off.

### Is SpecMap a replacement for Jira/Linear?

No. SpecMap handles specifications and progress tracking for AI assistants. Use Jira/Linear for team task management, sprints, and reporting. They complement each other.

### What AI assistants work with SpecMap?

SpecMap is designed for Claude Code but works with any AI assistant that can read markdown files and follow instructions.

---

## Installation

### Do I need special software?

Just your AI coding assistant (Claude Code) and optionally Git. The setup scripts require PowerShell (Windows) or Bash (Mac/Linux), which are standard.

### Can I add SpecMap to an existing project?

Yes! Use the `integrate` mode of the setup script, or manually copy the template files. Your existing code won't be touched.

### What if I already have a .gitignore?

Just add `features.archive.json` to your existing file. Don't replace it.

### The setup script won't run (permission error)

**Windows:** Run PowerShell as Administrator, or:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Mac/Linux:**
```bash
chmod +x specmap-setup.sh
```

---

## Workflow

### What's the difference between spec.md and a PRD?

`spec.md` uses the RULEMAP framework - 7 scored elements that ensure completeness. Traditional PRDs often miss UX, performance metrics, or clear ownership. RULEMAP catches these gaps.

### How strict is the 8.0 score requirement?

It's a guideline, not a hard block. But specs scoring below 8.0 typically have gaps that cause problems during implementation. The score helps you catch issues early.

### Can I skip /clarify and go straight to /plan?

Only if the spec has no `[NEEDS CLARIFICATION]` markers and scores ≥8.0. Otherwise, you'll hit the quality gate.

### How often should I run /track?

After every significant action. The AI typically does this automatically, but you can force an update anytime.

### What if I'm working on multiple features?

SpecMap supports multiple features. Each gets its own folder in `01-specifications/`. The `progress.md` file tracks which feature is currently active.

---

## Files

### What's the most important file?

`progress.md` - it's your save file. If this isn't updated, SpecMap can't help with context recovery.

### Can I edit the files manually?

Yes! They're just markdown and JSON. Edit them however you like, just maintain the structure.

### What's features.archive.json?

When you have 5+ completed features, archive old ones to this file to keep `features.json` lean. It's in `.gitignore` by default.

### Should I commit SpecMap files to git?

Yes! Commit:
- `SPECMAP.md`
- `features.json`
- `progress.md`
- `.claude/` folder
- `01-specifications/` folder

Don't commit:
- `features.archive.json` (optional, can be large)

---

## Troubleshooting

### The slash commands aren't working

1. Check that `.claude/commands/` exists with all 5 `.md` files
2. Restart Claude Code
3. Make sure you're in the project directory

### My RULEMAP scores are all low

Your feature needs more definition. Try:
- Being more specific about users (Audience)
- Adding measurable success criteria (Performance)
- Documenting error cases (Logic)
- Defining the visual/UX approach (Mood)

### progress.md is getting too long

Archive old session logs. Keep everything in SNAPSHOT SECTIONS, but trim old entries from HISTORY SECTIONS. The Cold Start Briefing should always be current.

### I lost context mid-session

Run through the Compaction Recovery Protocol:
1. Stop and read progress.md
2. Check Snapshot Integrity
3. Read Cold Start Briefing
4. Check Decisions table
5. Ask user if Resume Confidence < 3

### The AI keeps repeating work

Check the Session Log for 🟢 entries - these are completed. The AI should skip these. If it's repeating, the progress.md might be stale or the AI lost context.

### I forgot to update progress.md for several actions

Reconstruct it now:
1. Write a new "Last Known Good State" reflecting current reality
2. Update the Cold Start Briefing
3. Set Resume Confidence appropriately
4. Continue from there

---

## Best Practices

### How detailed should my /specify prompt be?

More detail = better spec. Instead of:
```
/specify dashboard
```

Try:
```
/specify admin-dashboard-showing-user-metrics-and-revenue
```

### Should I specify everything upfront?

No. Specify features as you need them. SpecMap is designed for iterative development.

### How do I handle changing requirements?

1. Update the spec with `/clarify [id]`
2. Re-score affected RULEMAP elements
3. Update plan if needed with `/plan [id]`
4. Update tasks if needed with `/tasks [id]`
5. Update progress.md

### What's the best way to hand off to another developer?

Make sure progress.md is current:
- Last Known Good State is accurate
- Cold Start Briefing is detailed
- Recent Decisions are logged
- Resume Confidence is honest

They (or their AI) can read progress.md and continue immediately.

---

## Advanced

### Can I customize the RULEMAP elements?

Yes, but carefully. The 7 elements cover most needs. If you modify them, update `.claude/commands/specify.md` accordingly.

### Can I integrate SpecMap with other tools?

SpecMap is designed to interface with other tools:
- **Jira/Linear:** Export features.json data
- **n8n/Temporal:** Trigger workflows on status changes
- **Vector DBs:** Store specs for semantic search

### How do I handle multiple team members?

Each person's AI reads the same progress.md. Keep it updated and use clear handoff notes in the Cold Start Briefing.

### What about branching/merging specs?

Treat specs like code - use git branches. Merge conflicts in JSON/markdown are usually easy to resolve.

---

## Getting Help

### Where can I report bugs?

Contact the SpecMap team or submit feedback through the channels provided with your distribution.

### How do I suggest improvements?

Same as bugs - we want your feedback! Tell us:
- What worked well
- What was confusing
- What's missing
- Ideas for improvement
