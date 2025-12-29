# Getting Started with SpecMap

This guide walks you through setting up SpecMap in your project and using it for the first time.

---

## Prerequisites

- **Claude Code** installed and working
- A project folder (new or existing)
- **Windows:** PowerShell 5.1+ (built into Windows 10+)
- **Mac/Linux:** Bash 4.0+ (standard)

---

## Installation

### Method 1: Setup Scripts (Recommended)

#### For a New Project

**Windows:**
```powershell
cd C:\path\to\specmap-distribution\scripts
.\specmap-setup.ps1 -Mode new -ProjectName "my-project" -ProjectPath "C:\Projects"
```

**Mac/Linux:**
```bash
cd /path/to/specmap-distribution/scripts
chmod +x specmap-setup.sh
./specmap-setup.sh new my-project ~/Projects
```

This creates a new folder with all SpecMap files ready to go.

#### For an Existing Project

**Windows:**
```powershell
.\specmap-setup.ps1 -Mode integrate -ProjectPath "C:\Projects\my-existing-project"
```

**Mac/Linux:**
```bash
./specmap-setup.sh integrate ~/Projects/my-existing-project
```

This adds SpecMap files to your existing project without touching your code.

---

### Method 2: Manual Installation

1. **Copy the template folder**

   Copy everything from `templates/specmap-starter/` into your project root.

2. **Replace placeholders**

   Open these files and replace the `{{PLACEHOLDER}}` values:

   | Placeholder | Replace With | Example |
   |-------------|--------------|---------|
   | `{{PROJECT_NAME}}` | Your project name | My Awesome App |
   | `{{PROJECT_TYPE}}` | Project type | web-app |
   | `{{PROJECT_DESCRIPTION}}` | Brief description | A task management tool |
   | `{{DATE}}` | Today's date | 2024-12-28 |
   | `{{TIMESTAMP}}` | Current time | 2024-12-28 14:30 |

   Files to edit:
   - `SPECMAP.md` (lines 1, ~70-80)
   - `features.json` (lines 3-5)
   - `progress.md` (lines 1-10, and throughout)

3. **Update .gitignore**

   If you have an existing `.gitignore`, add:
   ```
   features.archive.json
   ```

4. **Customize SPECMAP.md**

   Update the Tech Stack and Commands sections to match your project.

---

## Verify Installation

After installation, your project should have:

```
your-project/
├── .claude/
│   ├── CLAUDE.md
│   └── commands/
│       ├── specify.md
│       ├── clarify.md
│       ├── plan.md
│       ├── tasks.md
│       └── track.md
├── 01-specifications/
├── SPECMAP.md
├── features.json
├── progress.md
└── .gitignore (updated)
```

---

## Your First Feature

Now let's create your first feature specification.

### Step 1: Open Claude Code

Navigate to your project folder and start Claude Code.

### Step 2: Run /specify

Type:
```
/specify user-authentication
```

Claude will:
1. Ask clarifying questions about the feature
2. Generate a RULEMAP specification
3. Score each element (R-U-L-E-M-A-P)
4. Create `01-specifications/001-user-authentication/spec.md`
5. Register it in `features.json`
6. Update `progress.md`

### Step 3: Review the Spec

Check the generated `spec.md`. Look for:
- **[NEEDS CLARIFICATION]** markers - these need answers
- **Scores below 8** - these need more detail
- **Missing information** - add what's needed

### Step 4: Clarify if Needed

If there are ambiguities:
```
/clarify 001
```

Claude will ask questions and update the spec until it passes the quality gate (≥ 8.0 average).

### Step 5: Plan Implementation

Once the spec is ready:
```
/plan 001
```

This generates `plan.md` with milestones and technical decisions.

### Step 6: Break into Tasks

```
/tasks 001
```

This creates `tasks.md` with TDD-style task breakdown.

### Step 7: Implement

Start coding! After each completed action, run:
```
/track
```

Or Claude will update `progress.md` automatically.

---

## The Critical Habit

> **Update progress.md after EVERY action.**

This is the #1 rule of SpecMap. The `progress.md` file is your save file. If you:
- Switch to a new chat session
- Hit context limits
- Come back tomorrow
- Hand off to someone else

...any AI can read `progress.md` and continue immediately.

---

## Tips for Success

### 1. Start Small
Pick a simple feature for your first specification. Get comfortable with the workflow before tackling complex features.

### 2. Be Specific in /specify
Instead of `/specify dashboard`, try `/specify admin-dashboard-with-user-metrics`. More context = better spec.

### 3. Don't Skip Clarify
The `/clarify` step catches ambiguities early. It's faster to clarify now than refactor later.

### 4. Trust the Scores
If a RULEMAP element scores below 8, the spec needs work. Don't skip to implementation with a low-scoring spec.

### 5. Keep progress.md Updated
This cannot be overstated. A stale `progress.md` defeats the entire purpose of SpecMap.

---

## Common Issues

### "The slash commands don't work"

Make sure the `.claude/commands/` folder exists with all 5 `.md` files. Claude Code reads these to enable the commands.

### "My scores are all low"

This usually means the feature needs more definition. Ask yourself:
- Who exactly will use this?
- What's the specific flow?
- What are the success metrics?

### "progress.md is getting huge"

Archive old session logs. Keep the SNAPSHOT SECTIONS (top half) intact, but trim old HISTORY SECTIONS (bottom half).

### "I forgot to update progress.md"

Reconstruct it now. Write a "Last Known Good State" that captures current reality, then continue.

---

## Next Steps

- Read [RULEMAP-GUIDE.md](RULEMAP-GUIDE.md) to master specification writing
- Read [WORKFLOW-REFERENCE.md](WORKFLOW-REFERENCE.md) for detailed command documentation
- Check [FAQ.md](FAQ.md) for common questions

---

## Need Help?

If you're stuck:
1. Check the FAQ
2. Review the example spec in `examples/sample-spec.md`
3. Send feedback to the SpecMap team
