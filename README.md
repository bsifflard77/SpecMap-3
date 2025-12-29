# SpecMap 3.3.2

**Specification-Driven Development for AI-Assisted Projects**

---

## What is SpecMap?

SpecMap is a lightweight project management framework designed specifically for working with AI coding assistants like Claude Code. It solves a fundamental problem:

> **AI assistants are crash-prone processes with no memory guarantees.**

Every time you start a new session, switch contexts, or hit token limits, your AI assistant loses track of what it was doing. SpecMap fixes this with:

- **Save files** (not logs) that let any AI continue immediately
- **Cold start briefings** that restore context in seconds
- **Integrity checks** to verify state before proceeding

## The Core Philosophy

SpecMap is a **state persistence layer**. It's NOT:
- A task manager (use Jira/Linear for that)
- A workflow engine (use n8n/Temporal for that)
- An agent framework (use LangGraph/CrewAI for that)
- A memory database (use vector DBs for that)

SpecMap **interfaces with** these systems while staying simple, portable, and human-readable.

---

## Quick Start

### Option 1: Use the Setup Scripts (Recommended)

**Windows (PowerShell):**
```powershell
# New project
.\scripts\specmap-setup.ps1 -Mode new -ProjectName "my-app"

# Existing project
.\scripts\specmap-setup.ps1 -Mode integrate -ProjectPath "C:\Projects\my-app"
```

**Mac/Linux (Bash):**
```bash
# New project
./scripts/specmap-setup.sh new my-app

# Existing project
./scripts/specmap-setup.sh integrate ~/Projects/my-app
```

### Option 2: Manual Installation

1. Copy the contents of `templates/specmap-starter/` to your project
2. Replace the `{{PLACEHOLDER}}` values in the files
3. Start using the slash commands

---

## Core Files

SpecMap uses just 3 core files:

| File | Purpose | Updates |
|------|---------|---------|
| `SPECMAP.md` | Project rules, tech stack, critical operations | Rarely |
| `features.json` | Feature registry - what we're building | When features change |
| `progress.md` | Session save file - what's happening NOW | **After EVERY action** |

### The One Rule That Cannot Break

> **If progress.md isn't updated, SpecMap is broken.**
> Everything else can be imperfect. This cannot.

---

## The RULEMAP Framework

SpecMap replaces traditional PRDs with **RULEMAP specifications** - a 7-element framework ensuring completeness:

| Element | Focus | Score |
|---------|-------|-------|
| **R** - Role | Who owns this? Authority & responsibility | 1-10 |
| **U** - Understanding | Objectives & success criteria | 1-10 |
| **L** - Logic | User flows, system structure | 1-10 |
| **E** - Elements | Technical specs & constraints | 1-10 |
| **M** - Mood | UX/UI, experience, aesthetics | 1-10 |
| **A** - Audience | Target users & stakeholders | 1-10 |
| **P** - Performance | Metrics & acceptance criteria | 1-10 |

**Quality Gate:** Specifications must score **≥ 8.0 average** before implementation.

---

## Workflow

```
/specify [feature]  →  Create RULEMAP specification
        ↓
/clarify [id]       →  Resolve ambiguities
        ↓
/plan [id]          →  Generate implementation plan
        ↓
/tasks [id]         →  Break into TDD tasks
        ↓
implement           →  Build it
        ↓
/track              →  Update progress (do this constantly!)
```

---

## Slash Commands

| Command | Description |
|---------|-------------|
| `/specify [feature]` | Create a new RULEMAP specification |
| `/clarify [id]` | Resolve [NEEDS CLARIFICATION] markers |
| `/plan [id]` | Generate implementation plan from spec |
| `/tasks [id]` | Break plan into TDD tasks |
| `/track` | Update progress.md with current status |

---

## Project Structure

After installation, your project will have:

```
your-project/
├── .claude/
│   ├── CLAUDE.md              # AI instructions
│   └── commands/
│       ├── specify.md
│       ├── clarify.md
│       ├── plan.md
│       ├── tasks.md
│       └── track.md
├── 01-specifications/         # Feature specs go here
│   └── 001-feature-name/
│       ├── spec.md            # RULEMAP specification
│       ├── plan.md            # Implementation plan
│       └── tasks.md           # Task breakdown
├── SPECMAP.md                 # Project rules
├── features.json              # Feature registry
└── progress.md                # Session save file
```

---

## What's in This Package

```
distribution/
├── README.md                  # This file
├── docs/
│   ├── GETTING-STARTED.md     # Step-by-step setup guide
│   ├── RULEMAP-GUIDE.md       # How to write specifications
│   ├── WORKFLOW-REFERENCE.md  # Detailed workflow documentation
│   └── FAQ.md                 # Common questions
├── templates/
│   └── specmap-starter/       # Copy this to your project
├── scripts/
│   ├── specmap-setup.ps1      # Windows setup script
│   └── specmap-setup.sh       # Mac/Linux setup script
└── examples/
    └── sample-spec.md         # Example RULEMAP specification
```

---

## Requirements

- **Claude Code** (or similar AI coding assistant)
- **Git** (recommended for version control)
- **PowerShell 5.1+** (Windows) or **Bash 4.0+** (Mac/Linux) for setup scripts

---

## Feedback

This is a beta release. Your feedback helps improve SpecMap!

Please share:
- What worked well
- What was confusing
- What's missing
- Bugs or issues

---

## Version

**SpecMap 3.3.2**

*Specification-driven development with AI*
