# Lightweight Project Planning

A streamlined planning approach for learning projects, prototypes, and AI-first exploration.

---

## When to Use This

Use **lightweight planning** for:
- Course or bootcamp projects (like AICE)
- Weekend prototypes and experiments
- Learning new AI techniques or tools
- Solo exploration projects
- Time-boxed hackathons
- "Just trying something out"

For production apps, client work, or complex multi-week projects, use the [comprehensive planning workflow](project-planning.md).

---

## Philosophy

**Learning > Shipping**

The goal isn't to build the perfect product. The goal is to:
- Learn AI concepts by doing
- Experiment with new tools and techniques
- Build intuition through iteration
- Create something useful (even if imperfect)
- Have fun exploring

**Iterate, Don't Perfect**

- Start with a simple idea
- Build a basic version
- Learn what works
- Adapt and evolve
- Share and get feedback

**Flexibility Over Structure**

Your project can be as simple or complex as you want. The plan should guide you, not constrain you.

---

## The Lightweight Planning Template

Copy this template to start any learning project:

```markdown
# [Project Name]

## What Am I Building?
[2-3 sentences describing the idea and why it interests you]

## What Will I Learn?
- [Specific AI concept, tool, or technique #1]
- [Specific AI concept, tool, or technique #2]
- [Any other learning goals]

## What's In Scope?
**Core features (must-have):**
- [Feature 1]
- [Feature 2]
- [Feature 3]

**Nice-to-have (if time):**
- [Feature]
- [Feature]

**Out of scope:**
- [Explicitly not doing]
- [Explicitly not doing]

## Technologies
- Language: [Python, JavaScript, etc.]
- AI/LLM: [OpenAI, Anthropic, local model, etc.]
- Framework: [LangChain, none, custom, etc.]
- Other tools: [List any other key tools]

## Rough Timeline
- Week 1: [What will I work on?]
- Week 2: [What will I work on?]
- Week 3+: [Ongoing work or expansion]

## Success Looks Like
- [ ] [Core criteria 1]
- [ ] [Core criteria 2]
- [ ] [Learning goal achieved]
- [ ] [Bonus: nice-to-have completed]

## Questions & Unknowns
- [What am I unsure about?]
- [What might be challenging?]
- [Where might I need help?]
```

---

## Planning in 30 Minutes

### Step 1: Define the Idea (5 minutes)

**What are you building?**
- Write 2-3 sentences
- Focus on WHAT and WHY it interests you
- Don't overthink it

**Example:**
"A voice-powered recipe assistant that helps me cook by reading instructions out loud. I'm interested because I want to learn speech-to-text and text-to-speech, and I actually need this in my kitchen."

### Step 2: Identify Learning Goals (5 minutes)

**What do you want to learn through this project?**

Be specific:
- ❌ "Learn about AI"
- ✅ "Learn how to use OpenAI's Whisper API for speech recognition"
- ✅ "Understand RAG for retrieving relevant recipe steps"
- ✅ "Practice prompt engineering for conversational responses"

List 2-4 specific learning objectives.

### Step 3: Define Scope (10 minutes)

**Core features (must-have):**
- What's the absolute minimum for this to work?
- Usually 2-4 features max
- Be ruthlessly minimal

**Nice-to-have:**
- What would make it better?
- These come AFTER core works

**Out of scope:**
- What will you explicitly NOT do?
- Helps prevent feature creep

**Example:**
```
Core:
- Upload a recipe as text
- Ask questions about it
- Get voice responses

Nice-to-have:
- Store multiple recipes
- Recipe search

Out of scope:
- User accounts
- Mobile app
- Recipe recommendations
```

### Step 4: List Technologies (5 minutes)

**What tools will you use?**

Don't overthink this:
- Pick what you know or want to learn
- Start simple (can change later)
- List 3-5 key technologies

You can adapt as you go.

### Step 5: Rough Timeline (3 minutes)

**When will you work on what?**

Not a strict deadline - just a rough guide:
- "Week 1: Basic speech-to-text working"
- "Week 2: Add recipe storage and retrieval"
- "Week 3: Voice responses and polish"

Adjust as you learn.

### Step 6: Define Success (2 minutes)

**How will you know you're done?**

3-5 checkboxes that define "good enough":
- [ ] Core features work
- [ ] Learned [specific concept]
- [ ] Can demo it to someone
- [ ] [Your specific criteria]

---

## Working with AI on Planning

### Use AI to Help Plan

**Great prompts for planning:**

```
"I want to build [idea]. Help me break this into 3-4 core features
for an MVP."

"What AI concepts would I learn building [project description]?"

"I'm building [project]. What are potential challenges or
technical risks I should know about?"

"Suggest a simple tech stack for [project description].
I'm learning [specific tool/concept]."
```

### Planning FOR AI Development

Once you have your plan:
1. **Save it in your project repo** as `PLANNING.md`
2. **Reference it when prompting**: "Per the plan in PLANNING.md, let's build [feature]"
3. **Update it as you learn**: Plans change - document why
4. **Share it**: Get feedback early and often

---

## The Flexibility Framework

### You Can:
- ✅ Change scope mid-project
- ✅ Pivot to something more interesting
- ✅ Abandon features that don't work
- ✅ Add features that excite you
- ✅ Try a different approach
- ✅ Simplify if you're stuck

### Just Document Why:
- What changed?
- Why did you pivot?
- What did you learn?

This becomes valuable learning data.

---

## Example: Lightweight Plan

```markdown
# Recipe Voice Assistant

## What Am I Building?
A voice-powered cooking assistant that reads recipe instructions
aloud and answers questions while I'm cooking. I need this because
my hands are often messy in the kitchen!

## What Will I Learn?
- Using OpenAI Whisper API for speech-to-text
- Text-to-speech implementation with ElevenLabs or similar
- Basic RAG for retrieving recipe steps
- Prompt engineering for natural conversation

## What's In Scope?
Core features:
- Upload recipe as text file
- Voice question input
- Voice answer output
- Retrieve relevant recipe steps

Nice-to-have:
- Store multiple recipes
- Timer integration
- Ingredient substitutions

Out of scope:
- User accounts
- Recipe database
- Mobile app
- Multi-language support

## Technologies
- Python
- OpenAI API (Whisper + GPT-4)
- LangChain for RAG
- Streamlit for simple UI
- ElevenLabs for TTS

## Rough Timeline
- Week 1: Basic text-to-speech working with hardcoded recipe
- Week 2: Add speech-to-text for questions
- Week 3: RAG for multiple recipes
- Week 4: Polish and share

## Success Looks Like
- [ ] Can ask recipe questions with voice
- [ ] Get spoken answers back
- [ ] Works with at least 3 different recipes
- [ ] Learned Whisper, TTS, and basic RAG
- [ ] Demo it to my partner while actually cooking

## Questions & Unknowns
- Is Whisper accurate enough in noisy kitchen?
- How do I handle timing (e.g., "set timer for 10 min")?
- Cost of TTS - might need to use cheaper option
```

---

## Common Lightweight Planning Mistakes

### 1. Overscoping
**Problem**: "I'll build a full meal planning app with AI nutrition analysis and shopping lists"
**Fix**: Pick ONE core feature for v1

### 2. Perfectionism
**Problem**: Spending 2 days on perfect plan
**Fix**: 30 minutes max. Start building.

### 3. No Learning Goals
**Problem**: Just building without identifying what you'll learn
**Fix**: Explicit learning objectives guide the project

### 4. Vague Success Criteria
**Problem**: "Make it good"
**Fix**: Specific, achievable checkboxes

### 5. Planning in Isolation
**Problem**: Never sharing plan, missing obvious issues
**Fix**: Share early, get feedback, iterate

---

## Workflow Integration

### Build Your Workflow Repo

As you work on projects, capture what works:

**Create a workflow repository:**
```
my-ai-workflow/
├── README.md
├── prompts/
│   ├── code-review.md
│   ├── debugging.md
│   └── testing.md
├── templates/
│   └── lightweight-plan-template.md
└── learnings/
    └── what-worked.md
```

**Capture:**
- Prompts that work well
- Patterns you discover
- Mistakes you made
- Lessons learned

This becomes YOUR development practice over time.

See the AICE exercise: ["Create Your Personalized AI Workflow"](https://github.com/aice-nov-25/aice-overview/blob/main/exercises/create-personalized-workflow.md)

---

## Sharing & Feedback

### Where to Share
- Course Discord channels
- GitHub discussions
- Developer communities
- Twitter/social media
- Show-and-tell sessions

### What to Share
**When planning:**
- Your initial plan
- Specific questions or concerns
- Requests for feedback

**During development:**
- Weekly progress updates
- Challenges you're facing
- Cool things you discovered
- Requests for help

**When done:**
- Demo or video
- What you learned
- What you'd do differently
- Code repo

### Getting Better Feedback

**Specific > General:**
- ❌ "What do you think?"
- ✅ "Is my scope too ambitious for 2 weeks?"
- ✅ "Any concerns with using LangChain for this?"

---

## Evolution Over Time

### Week 1: Initial Plan
- Use the template
- 30 minutes planning
- Start building

### Week 2: Reality Check
- What's working?
- What's harder than expected?
- Adjust scope if needed
- Update PLANNING.md

### Week 3+: Iterate
- Keep building
- Document learnings
- Adapt as needed
- Share progress

### Project Complete: Reflect
- Did you learn what you wanted?
- What would you do differently?
- What patterns emerged?
- Add to your workflow repo

---

## Graduating to Comprehensive Planning

When you're ready for production work, refer to [comprehensive project planning](project-planning.md).

**Signs you need comprehensive planning:**
- Client or employer project
- Multiple stakeholders
- Multi-week timeline
- Team collaboration
- Production deployment
- Need detailed architecture
- Complex technical decisions

**You can combine both:**
- Start lightweight for exploration
- Add comprehensive elements as project solidifies
- Use what serves the project

---

## Quick Checklist

Before you start coding:

**Planning Complete:**
- [ ] Can describe project in 2-3 sentences
- [ ] Listed 2-4 specific learning goals
- [ ] Defined core features (2-4 max)
- [ ] Listed technologies to use
- [ ] Rough weekly timeline
- [ ] Clear success criteria
- [ ] Saved PLANNING.md in project repo

**Ready to Build:**
- [ ] Shared plan for feedback (optional but recommended)
- [ ] Know what to build first
- [ ] Have development environment ready
- [ ] Excited to start!

---

## Remember

**Perfect plans don't exist.**

The best plan is:
- Simple enough to start today
- Clear enough to guide you
- Flexible enough to adapt
- Documented enough to learn from

**Your plan will change.** That's fine. That's learning.

**Start small. Build. Learn. Iterate.**

---

## Resources

**Planning:**
- This template (copy-paste it!)
- [AICE "Plan Your Personal Project"](https://github.com/aice-nov-25/aice-overview/blob/main/exercises/plan-your-personal-project.md)
- [Comprehensive Planning](project-planning.md) (for later)

**Workflows:**
- [AICE "Research AI Workflows"](https://github.com/aice-nov-25/aice-overview/blob/main/exercises/research-ai-workflows.md)
- [AICE "Create Personalized Workflow"](https://github.com/aice-nov-25/aice-overview/blob/main/exercises/create-personalized-workflow.md)

**Inspiration:**
- [Promptkit](https://github.com/aice-nov-25/promptkit) - Prompt collections
- [AI Dev Tasks](https://github.com/snarktank/ai-dev-tasks) - Task workflows
- [_ai.dev](https://github.com/joshuavial/_ai.dev) - Comprehensive system

---

*Created: 2025-12-16*
*Inspired by JV's AICE course philosophy*
*For production planning, see: [Comprehensive Project Planning](project-planning.md)*
