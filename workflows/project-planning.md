# Project Planning Workflow

A systematic approach to planning software projects when building with AI assistance.

---

## Table of Contents
- [Why Planning Matters](#why-planning-matters)
- [Planning Phases](#planning-phases)
- [Planning Template](#planning-template)
- [AI-First Considerations](#ai-first-considerations)
- [Common Pitfalls](#common-pitfalls)
- [Tools and Resources](#tools-and-resources)

---

## Why Planning Matters

**The AI Paradox**: AI makes coding so fast that *poor planning* becomes the bottleneck, not coding speed.

### Without Planning
- Build features you don't need
- Realize architecture won't scale
- Redo work multiple times
- Ship projects that miss the mark

### With Planning
- Clear direction for AI prompts
- Fewer dead ends and rewrites
- Confidence in technical decisions
- Faster delivery of the *right* solution

**Rule**: Spend 20% of estimated time planning before writing code.

---

## Planning Phases

### Phase 1: Define the Problem (30 min - 2 hours)

**What problem are you solving?**

Write this down clearly:
```
Problem Statement:
[Who] needs [what] because [why].

Example: "Small business owners need a simple invoicing tool
because current solutions are too complex and expensive."
```

**Success Criteria:**
- What does success look like?
- How will you measure it?
- What's the minimum to be useful?

**Questions to Answer:**
- Who is this for?
- What pain does it solve?
- Why now? Why you?
- What's the smallest useful version?

### Phase 2: Scope the Solution (1-3 hours)

**Core Features (Must Have)**

List 3-5 features that define the MVP:
```
1. Feature name
   - What it does
   - Why it's essential
   - How users interact with it

Example:
1. Create Invoice
   - Users can input line items, customer info, totals
   - Essential: can't invoice without it
   - Simple form → generates PDF
```

**Nice-to-Have Features (Later)**

List features to defer:
- Keeps scope tight
- Prevents feature creep
- Documents future roadmap

**Out of Scope**

Explicitly state what you WON'T build:
- Prevents mission creep
- Sets boundaries for AI prompts
- Manages stakeholder expectations

### Phase 3: Technical Planning (2-5 hours)

**Architecture Decisions**

Make key technical choices upfront:

```
Technology Stack:
- Frontend: [React, Vue, vanilla JS?]
- Backend: [Node, Python, serverless?]
- Database: [PostgreSQL, MongoDB, Firebase?]
- Hosting: [Vercel, AWS, Heroku?]

Why these choices:
- [Reason 1]
- [Reason 2]
```

**Data Model**

Sketch your data structure:
```
User:
  - id
  - email
  - name
  - created_at

Invoice:
  - id
  - user_id (FK)
  - customer_name
  - line_items (JSON)
  - total
  - status
```

**Key Integrations**
- External APIs needed
- Authentication approach
- Payment processing
- File storage

**Risk Assessment**
- What could go wrong?
- Technical unknowns
- Learning required
- Mitigation strategies

### Phase 4: Break Down the Work (1-2 hours)

**Create Development Milestones**

Break project into 3-5 major milestones:

```
Milestone 1: Basic Infrastructure (2-3 days)
- Set up project structure
- Configure database
- Basic authentication
- Deploy pipeline

Milestone 2: Core Feature (3-5 days)
- [Feature implementation]
- Basic UI
- Data persistence
- Testing

Milestone 3: [Next feature]
...
```

**User Stories or Tasks**

For each milestone, list specific tasks:

```
User Story Format:
"As a [user type], I want to [action] so that [benefit]"

Example:
"As a business owner, I want to create an invoice
so that I can bill my customers"

Tasks:
- [ ] Design invoice form
- [ ] Create Invoice model
- [ ] Build form component
- [ ] Add validation
- [ ] Generate PDF
- [ ] Write tests
```

**Estimation**

Rough time estimates:
- Helps prioritize
- Sets realistic expectations
- Highlights complexity

*Note: As a beginner, double your estimates!*

### Phase 5: Define Done (30 min)

**Definition of Done**

What must be true to ship:
- [ ] Core features work
- [ ] Basic tests pass
- [ ] No critical bugs
- [ ] Documented (README, comments)
- [ ] Deployed and accessible
- [ ] [Project-specific criteria]

**Launch Checklist**
- [ ] Security review (no exposed secrets)
- [ ] Performance acceptable
- [ ] Mobile responsive (if applicable)
- [ ] Error handling in place
- [ ] Monitoring/logging set up

---

## Planning Template

Use this for every project:

```markdown
# [Project Name] - Planning Doc

## Problem Statement
[Who] needs [what] because [why].

## Success Criteria
- [Measure 1]
- [Measure 2]
- [Measure 3]

## Core Features (MVP)
1. [Feature 1]
   - Description
   - User interaction
   - Why essential

2. [Feature 2]
   ...

## Nice-to-Have (v2)
- [Feature]
- [Feature]

## Explicitly Out of Scope
- [Feature]
- [Feature]

## Technical Stack
- Frontend:
- Backend:
- Database:
- Hosting:
- Key libraries:

Why: [Brief rationale]

## Data Model
```
[Sketch your schema]
```

## Key Technical Decisions
1. [Decision]
   - Reason:
   - Trade-offs:

## Risks & Unknowns
- [Risk 1] → [Mitigation]
- [Risk 2] → [Mitigation]

## Milestones
### Milestone 1: [Name] (X days)
- [ ] Task
- [ ] Task

### Milestone 2: [Name] (X days)
...

## Definition of Done
- [ ] [Criteria]
- [ ] [Criteria]

## Timeline
Start: [Date]
Target launch: [Date]
Total estimate: [X days/weeks]
```

---

## AI-First Considerations

### Planning WITH AI

**Use AI to:**
- Brainstorm features
- Validate technical decisions
- Identify risks you haven't considered
- Break down complex tasks
- Research best practices

**Example prompts:**
```
"I'm building [project]. What are potential technical risks?"

"Help me break down 'user authentication' into specific tasks"

"What's a sensible data model for [domain]?"

"Critique my tech stack choice: [stack]. What am I missing?"
```

### Planning FOR AI Development

**Structure planning docs for AI consumption:**

1. **Be specific** - Vague plans → vague AI output
2. **Document decisions** - AI needs context for prompts
3. **Create reference** - Link to planning doc in prompts
4. **Update as you go** - Keep it current

**Working pattern:**
```
1. Create planning doc
2. Start coding session
3. Reference planning doc: "Per the plan in [doc], let's build [feature]"
4. AI has full context
5. Better, more aligned code
```

### Avoiding AI-Induced Scope Creep

**Problem**: AI makes adding features *too easy*

**Solution**: Planning doc as guardrails

Before building anything:
- Is it in the plan?
- If not, is it truly essential?
- Can it wait for v2?

**Decision framework:**
```
New feature idea mid-project:
1. Write it in "Nice-to-Have" section
2. Finish current milestone
3. Review at milestone completion
4. Add to plan if still important
```

---

## Common Pitfalls

### 1. Planning Too Much
**Problem**: Perfect plan, no code written
**Solution**: Time-box planning (max 1 day for small projects)

### 2. Planning Too Little
**Problem**: Constantly changing direction
**Solution**: Force yourself through all planning phases

### 3. Not Updating the Plan
**Problem**: Plan becomes stale and useless
**Solution**: Review/update at each milestone

### 4. Ignoring the Plan
**Problem**: Plan exists but you wing it anyway
**Solution**: Reference plan in every AI prompt

### 5. Planning Alone
**Problem**: Miss obvious issues
**Solution**: Run plan by AI, mentor, or peer

### 6. Overengineering
**Problem**: Planning for scale you don't need
**Solution**: Ask "Do I need this for v1?" for every decision

---

## Project Planning Checklist

Before starting to code:

**Problem Definition**
- [ ] Clear problem statement written
- [ ] Success criteria defined
- [ ] Target user identified

**Scope**
- [ ] Core features listed (3-5 max for MVP)
- [ ] Nice-to-haves documented
- [ ] Out-of-scope items listed

**Technical**
- [ ] Tech stack decided with rationale
- [ ] Data model sketched
- [ ] Key integrations identified
- [ ] Risks assessed

**Execution**
- [ ] Work broken into milestones
- [ ] Tasks identified for Milestone 1
- [ ] Definition of Done created
- [ ] Timeline estimated

**Validation**
- [ ] Plan reviewed by AI for gaps
- [ ] Plan reviewed by peer/mentor (if available)
- [ ] Confident you can start coding

---

## Tools and Resources

### Planning Tools
- **Notion** - Comprehensive planning docs
- **Markdown files** - Simple, version-controlled
- **Miro/Excalidraw** - Visual architecture diagrams
- **GitHub Issues/Projects** - Task tracking

### Architecture Resources
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [The Twelve-Factor App](https://12factor.net/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)

### Estimation Guides
- Story points for complexity
- T-shirt sizing (S/M/L/XL)
- Hour estimates (with 2x buffer for beginners)

---

## Sample Planning Timeline

**Small Project (Weekend app)**
- Planning: 4-6 hours
- Development: 12-20 hours
- Testing/Polish: 4-6 hours

**Medium Project (Week-long)**
- Planning: 1 day
- Development: 3-4 days
- Testing/Polish: 1-2 days

**Large Project (Multi-week)**
- Planning: 2-3 days
- Development: Iterative milestones
- Testing/Polish: Ongoing

---

## Working with This Document

### First Time Planning
1. Read this entire guide
2. Use the template
3. Take time on each section
4. Review with AI before coding

### Experienced Planner
1. Jump to template
2. Fill it out
3. Quick review
4. Start coding

### Mid-Project
1. Return to planning doc
2. Update as you learn
3. Adjust scope/timeline
4. Document decisions

---

## Remember

**Planning is not wasted time.**

Every hour planning saves 3+ hours coding in the wrong direction.

With AI, you can code fast. Planning ensures you're coding the *right thing* fast.

**Your planning doc is:**
- Your roadmap when lost
- Context for better AI prompts
- Documentation for future you
- Proof of thoughtful development

---

## Next Steps

After planning:
1. Save planning doc in project root: `PLANNING.md`
2. Create GitHub repo with initial commit
3. Set up project structure per plan
4. Start Milestone 1
5. Reference plan in every coding session

**Remember**: The plan will change. That's fine. Document *why* it changed.

---

*For companion workflow, see: [Git Workflow](git-workflow.md)*

*Created: 2025-12-16*
