# SpecMap Workflow Reference

Complete documentation for SpecMap commands and workflows.

---

## Overview

SpecMap follows a linear workflow:

```
specify → clarify → plan → tasks → implement → track
```

Each stage has quality gates that must pass before proceeding.

---

## Commands

### /specify [feature-name]

**Purpose:** Create a new RULEMAP specification for a feature.

**Usage:**
```
/specify user-authentication
/specify payment-integration-stripe
/specify admin-dashboard
```

**What it does:**
1. Asks clarifying questions about the feature
2. Generates a RULEMAP specification with 7 elements
3. Scores each element (1-10)
4. Creates folder: `01-specifications/[XXX]-[feature-name]/`
5. Creates file: `spec.md`
6. Registers feature in `features.json`
7. Updates `progress.md`

**Output structure:**
```
01-specifications/
└── 001-user-authentication/
    └── spec.md
```

**Quality gate:** Spec must exist before `/clarify` or `/plan`.

---

### /clarify [feature-id]

**Purpose:** Resolve ambiguities and improve specification quality.

**Usage:**
```
/clarify 001
/clarify 001-user-authentication
```

**What it does:**
1. Reads the feature's `spec.md`
2. Identifies all `[NEEDS CLARIFICATION]` markers
3. Asks targeted questions for each ambiguity
4. Updates `spec.md` with answers
5. Re-scores RULEMAP elements
6. Updates `progress.md`

**When to use:**
- Spec has `[NEEDS CLARIFICATION]` markers
- Any RULEMAP element scores below 8
- Stakeholder feedback requires changes

**Quality gate:** No `[NEEDS CLARIFICATION]` markers and ≥8.0 average score required before `/plan`.

---

### /plan [feature-id]

**Purpose:** Generate implementation plan from a clarified specification.

**Usage:**
```
/plan 001
```

**Prerequisites:**
- Spec must have RULEMAP score ≥ 8.0
- No `[NEEDS CLARIFICATION]` markers

**What it does:**
1. Verifies spec passes quality gate
2. Analyzes technical requirements from spec
3. Defines implementation milestones
4. Identifies dependencies between components
5. Documents technical decisions
6. Creates file: `plan.md`
7. Updates `features.json` with milestones
8. Updates `progress.md`

**Output structure:**
```
01-specifications/
└── 001-user-authentication/
    ├── spec.md
    └── plan.md    ← NEW
```

**Plan contents:**
- Milestones with deliverables
- Technical architecture decisions
- Dependencies and sequencing
- Risk considerations
- Time-independent steps (no duration estimates)

---

### /tasks [feature-id]

**Purpose:** Break implementation plan into actionable TDD tasks.

**Usage:**
```
/tasks 001
```

**Prerequisites:**
- Plan must be complete (`plan.md` exists)
- All milestones defined

**What it does:**
1. Reads `plan.md`
2. Breaks each milestone into discrete tasks
3. Defines test-first approach for each task
4. Sets task dependencies
5. Links tasks to acceptance criteria
6. Creates file: `tasks.md`
7. Updates `features.json` with tasks
8. Updates `progress.md`

**Output structure:**
```
01-specifications/
└── 001-user-authentication/
    ├── spec.md
    ├── plan.md
    └── tasks.md   ← NEW
```

**Task format:**
```markdown
### 001-T-001: Create user database schema

**Test First:**
- [ ] Test: User table exists with required columns
- [ ] Test: Unique constraint on email
- [ ] Test: Password hash column is sufficient length

**Implementation:**
- Create migration file
- Define User model
- Run migration

**Depends On:** None
**Acceptance Criteria:** 001-A-001
```

---

### /track

**Purpose:** Update progress tracking with current session status.

**Usage:**
```
/track
```

**What it does:**
1. Reviews current session work
2. Updates completed items in Session Log
3. Logs in-progress items
4. Notes any blockers
5. Updates timestamps
6. Refreshes Last Known Good State
7. Updates Resume Confidence

**When to use:**
- After completing any task
- When switching focus
- Before ending a session
- When encountering blockers

**Critical rule:** This should happen after EVERY significant action. The AI assistant typically does this automatically, but you can force an update with `/track`.

---

## File Reference

### SPECMAP.md

**Purpose:** Project rules and configuration.

**Key sections:**
- Mental Model (SpecMap philosophy)
- Critical Rules (must-follow guidelines)
- Critical Operations (require human approval)
- Project Overview
- Tech Stack
- Commands
- Security Checklist

**Update frequency:** Rarely (only when project fundamentals change)

---

### features.json

**Purpose:** Feature registry and counters.

**Structure:**
```json
{
  "project": {
    "name": "project-name",
    "type": "web-app",
    "created": "2024-12-28",
    "version": "1.0.0"
  },
  "features": [
    {
      "id": "001",
      "name": "user-authentication",
      "description": "...",
      "priority": "high",
      "status": "in-progress",
      "tasks": [...],
      "acceptance": [...]
    }
  ],
  "counters": {
    "feature": 1,
    "requirement": 5,
    "task": 12,
    ...
  }
}
```

**Update frequency:** When features/tasks change

---

### progress.md

**Purpose:** Session save file - the critical state document.

**Key sections:**

**SNAPSHOT SECTIONS (Sacred - Never Delete):**
- Last Known Good State
- Resume Confidence
- Snapshot Integrity Check
- Context Budget
- Active Task (with Cold Start Briefing)
- Feature Status
- Decisions

**HISTORY SECTIONS (Archive When Needed):**
- Session Log
- Backlog
- Questions
- Blockers
- Resume Instructions

**Update frequency:** After EVERY action

**The One Rule:**
> If progress.md isn't updated, SpecMap is broken.

---

## Tracking IDs

All items use a consistent ID format:

```
[FEATURE]-[TYPE]-[NUMBER]
```

| Code | Type | Example |
|------|------|---------|
| F | Feature | 001-F |
| R | Requirement | 001-R-015 |
| T | Task | 001-T-042 |
| Q | Question | 001-Q-007 |
| D | Decision | 001-D-003 |
| I | Issue | 001-I-001 |
| A | Acceptance | 001-A-012 |
| M | Milestone | 001-M-002 |

---

## Quality Gates

### Specification Gate
- RULEMAP average ≥ 8.0
- No `[NEEDS CLARIFICATION]` markers
- All 7 elements addressed

### Planning Gate
- All technical decisions made
- Milestones defined
- Dependencies mapped

### Task Gate
- All requirements have tasks
- Dependencies are clear
- Test criteria defined

### Implementation Gate
- All tests passing
- Acceptance criteria met
- Security checklist complete

---

## Session Recovery

When starting a new session or recovering from context loss:

1. **READ** progress.md completely
2. **CHECK** Last Known Good State (first paragraph)
3. **RUN** Snapshot Integrity Check
4. **CHECK** Resume Confidence - if < 3, clarify with user
5. **READ** Cold Start Briefing in Active Task
6. **CHECK** Decisions table
7. **CONTINUE** from where it left off
8. **DON'T** repeat completed work (check 🟢 entries)

---

## Compaction Recovery

If you notice context loss mid-session:

1. **STOP** - Don't guess
2. **READ** progress.md from top
3. **RUN** Snapshot Integrity Check
4. **READ** Cold Start Briefing
5. **CHECK** Decisions table
6. **UPDATE** Resume Confidence (probably 2/5)
7. **ASK** user if confidence < 3

---

## Critical Operations

These require human approval before execution:

- Deleting files or data
- Database migrations
- Production API calls
- Git operations on main branch
- Actions that cost money
- Security-sensitive changes
- Installing security-affecting dependencies

**Protocol:** State what you're doing, why, and wait for "proceed".
