# RULEMAP Specification Guide

RULEMAP is SpecMap's framework for writing comprehensive feature specifications. This guide teaches you how to write specs that pass the quality gate.

---

## What is RULEMAP?

RULEMAP is a 7-element framework that replaces traditional PRDs (Product Requirements Documents). Each element captures a critical aspect of a feature:

| Letter | Element | Key Question |
|--------|---------|--------------|
| **R** | Role | Who owns this and who's responsible? |
| **U** | Understanding | What problem are we solving and why? |
| **L** | Logic | How does the system flow and behave? |
| **E** | Elements | What are the technical specifications? |
| **M** | Mood | What's the user experience and feel? |
| **A** | Audience | Who are the users and stakeholders? |
| **P** | Performance | How do we measure success? |

---

## The Quality Gate

Every RULEMAP specification is scored:

- Each element: **1-10 points**
- Total possible: **70 points**
- **Minimum to proceed: 56/70 (8.0 average)**

If any element has `[NEEDS CLARIFICATION]` markers, the spec cannot proceed to planning.

---

## Element Deep Dive

### R - Role (Authority & Responsibility)

**What to define:**
- Product owner / decision maker
- Technical lead
- Stakeholders who must approve
- Who maintains this after launch

**Score high when:**
- Clear ownership is defined
- Decision-making authority is explicit
- Escalation paths are documented
- Maintenance responsibilities are assigned

**Example:**
```markdown
## Role

**Product Owner:** Sarah Chen (Product Manager)
**Technical Lead:** Marcus Johnson (Senior Engineer)
**Stakeholders:**
- Legal team (compliance review)
- Security team (auth review)
**Post-Launch:** Platform team owns maintenance

**Decision Authority:**
- UX changes: Product Owner
- Architecture: Technical Lead
- Security exceptions: Security team sign-off required
```

---

### U - Understanding (Objectives & Success)

**What to define:**
- The problem being solved
- Why it matters now
- Success criteria (measurable)
- What's explicitly out of scope

**Score high when:**
- Problem statement is specific, not vague
- Business value is articulated
- Success is measurable (numbers!)
- Scope boundaries are clear

**Example:**
```markdown
## Understanding

**Problem:** Users abandon checkout at payment step (34% drop-off)
because we only support credit cards. Competitors offer 5+ payment methods.

**Why Now:** Q1 revenue target requires 15% conversion improvement.
Adding PayPal alone could recover 40% of abandonment.

**Success Criteria:**
- Checkout completion rate increases from 66% to 76%
- PayPal accounts for 25%+ of transactions within 60 days
- Zero increase in payment-related support tickets

**Out of Scope:**
- Cryptocurrency payments
- Buy-now-pay-later integrations
- International payment methods (Phase 2)
```

---

### L - Logic (Structure & Flow)

**What to define:**
- User flows (step by step)
- System behavior
- State transitions
- Error handling
- Edge cases

**Score high when:**
- Flows are detailed and sequential
- All branches/decisions are covered
- Error states are defined
- Edge cases are documented

**Example:**
```markdown
## Logic

### Primary Flow: PayPal Checkout
1. User clicks "Pay with PayPal" button
2. System redirects to PayPal OAuth
3. User authenticates with PayPal
4. PayPal returns authorization token
5. System creates payment intent
6. User confirms on our checkout page
7. System captures payment
8. Order confirmation displayed

### Error Handling
| Error | System Response |
|-------|-----------------|
| PayPal auth cancelled | Return to payment selection, show message |
| Payment declined | Show decline reason, offer retry |
| Network timeout | Retry 3x, then show error with support link |
| Duplicate submission | Detect and show existing order |

### Edge Cases
- User has PayPal but no funding source → PayPal handles, we show their error
- Browser back button during flow → Detect and restart cleanly
- Session expires mid-checkout → Preserve cart, require re-auth
```

---

### E - Elements (Specifications & Constraints)

**What to define:**
- Technical requirements
- Data structures
- API contracts
- Constraints and limitations
- Dependencies

**Score high when:**
- Technical specs are precise
- Data formats are defined
- APIs are documented
- Constraints are explicit
- Dependencies are listed

**Example:**
```markdown
## Elements

### Technical Requirements
- PayPal Commerce Platform SDK v2.x
- Server-side integration (not client-only)
- Webhook handling for async events

### Data Structure
```json
{
  "payment_method": "paypal",
  "paypal_order_id": "string",
  "payer_id": "string",
  "status": "pending|authorized|captured|failed",
  "amount": { "value": "decimal", "currency": "USD" }
}
```

### API Endpoints
- `POST /api/payments/paypal/create` - Create PayPal order
- `POST /api/payments/paypal/capture` - Capture authorized payment
- `POST /api/webhooks/paypal` - Handle PayPal events

### Constraints
- PayPal sandbox for dev/staging, live for production
- Maximum transaction: $10,000 (PayPal limit)
- Refunds must be processed within 180 days

### Dependencies
- PayPal Business account (exists)
- SSL certificate (exists)
- Webhook endpoint publicly accessible
```

---

### M - Mood (Experience & Aesthetics)

**What to define:**
- User experience goals
- Visual design direction
- Interaction patterns
- Tone and messaging
- Accessibility requirements

**Score high when:**
- UX goals are specific
- Visual direction is clear
- Interactions are defined
- Copy/messaging is outlined
- Accessibility is addressed

**Example:**
```markdown
## Mood

### Experience Goals
- Payment feels secure and trustworthy
- Transition to PayPal is seamless, not jarring
- Return to our site feels like continuation, not restart

### Visual Design
- PayPal button uses official branded asset
- Button same height as existing "Pay with Card" button
- Loading state matches our existing spinner pattern

### Interactions
- Button hover: subtle lift shadow
- Click: immediate loading state (no delay)
- Return from PayPal: smooth fade-in of confirmation

### Messaging
- Button text: "Pay with PayPal" (not "Checkout with PayPal")
- Success: "Payment complete! Your order is confirmed."
- Error: "Payment didn't go through. Please try again or use a different method."

### Accessibility
- Button meets WCAG 2.1 AA contrast
- Keyboard navigable
- Screen reader announces "Pay with PayPal button"
```

---

### A - Audience (Users & Stakeholders)

**What to define:**
- Primary users
- Secondary users
- User characteristics
- Stakeholder interests
- Personas (if helpful)

**Score high when:**
- Users are specifically defined
- User needs are articulated
- Stakeholder concerns addressed
- Edge user groups considered

**Example:**
```markdown
## Audience

### Primary Users
**Online Shoppers (ages 25-54)**
- Already have PayPal accounts (68% of target demographic)
- Prefer not entering card details on new sites
- Mobile-heavy (54% of our traffic)

### Secondary Users
**Guest Checkout Users**
- Don't want to create account with us
- PayPal lets them checkout without our account

### User Characteristics
- Tech comfort: Medium to high
- Trust concern: High (why they want PayPal)
- Patience: Low (will abandon if flow is slow)

### Stakeholders
| Stakeholder | Primary Interest |
|-------------|------------------|
| Finance | Revenue impact, fee structure |
| Legal | Compliance, terms updates |
| Support | Training, new ticket types |
| Marketing | Messaging, announcement |
```

---

### P - Performance (Metrics & Success)

**What to define:**
- KPIs to track
- Baseline measurements
- Target improvements
- Monitoring approach
- Acceptance criteria

**Score high when:**
- Metrics are specific and measurable
- Baselines are documented
- Targets are realistic
- Monitoring is planned
- Acceptance criteria are testable

**Example:**
```markdown
## Performance

### Key Metrics
| Metric | Baseline | Target | Measurement |
|--------|----------|--------|-------------|
| Checkout completion | 66% | 76% | Analytics |
| PayPal adoption | 0% | 25% | Payment data |
| Payment errors | 2.1% | <2.5% | Error logs |
| Checkout time | 45s avg | <50s avg | Analytics |

### Monitoring
- Real-time: PayPal API health dashboard
- Daily: Transaction success rates
- Weekly: Adoption trend review

### Acceptance Criteria
- [ ] User can complete purchase with PayPal
- [ ] Payment appears in admin within 5 minutes
- [ ] Refund can be processed through admin
- [ ] Error states display correct messaging
- [ ] Mobile checkout works on iOS Safari and Chrome Android
- [ ] Page load time <3s with PayPal button
```

---

## Writing Tips

### 1. Be Specific, Not Vague

**Bad:** "Users should be able to pay easily"
**Good:** "Users complete PayPal checkout in <60 seconds with max 3 clicks"

### 2. Use Numbers

**Bad:** "Should be fast"
**Good:** "API response <200ms at p95"

### 3. Define the Negative

**Bad:** Only describe happy path
**Good:** Document errors, edge cases, what's out of scope

### 4. Think in Testable Statements

**Bad:** "Good user experience"
**Good:** "User can complete flow without documentation"

### 5. Reference Existing Patterns

**Bad:** "Design a new button style"
**Good:** "Match existing CTA button pattern from design system"

---

## Scoring Rubric

Use this to self-assess before submitting for review:

| Score | Meaning |
|-------|---------|
| 9-10 | Complete, detailed, no questions remain |
| 7-8 | Solid coverage, minor gaps acceptable |
| 5-6 | Partial coverage, needs clarification |
| 3-4 | Significant gaps, major rework needed |
| 1-2 | Barely addressed, start over |

**Remember:** An 8.0 average is the minimum. If one element scores 5, others must score 9+ to compensate.

---

## Common Pitfalls

1. **Skipping Mood** - UX matters, don't leave it vague
2. **Vague Performance** - "Fast" is not a metric
3. **Unclear Role** - Who decides when there's disagreement?
4. **Missing Edge Cases** - What happens when things go wrong?
5. **No Scope Boundaries** - Define what you're NOT building

---

## Template

See `examples/sample-spec.md` for a complete RULEMAP specification template you can copy and fill in.
