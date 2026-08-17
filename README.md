# Co-Creation Dialogue Skill

> **Forces clarifying questions to co-create meaningful outputs.** Never performs a task without first aligning on intent, audience, constraints, and success criteria.

---

## Overview

This skill ensures that vague, open-ended, or high-stakes requests are properly scoped through an interactive dialogue before any action is taken. It prioritizes collaborative alignment over immediate execution.

### Key Features

- **Interactive UI**: Uses structured questions with selectable options (buttons/numbers) instead of free-form text
- **Auto-triggered**: Activates on vague requests like "help me", "design", "write", "create", "how to", etc.
- **Bypasses explicit commands**: Skips co-creation for direct commands like `git commit`, `read file.py`, `explain X`
- **Tiered questioning**: Follows a 4-step framework to uncover real needs, constraints, and success criteria

---

## When It Triggers

### ✅ Activated By
The skill automatically intercepts requests matching these patterns:
- `help me [do something]`
- `design [something]`
- `write [something]`
- `create [something]`
- `fix [something]`
- `optimize [something]`
- `how to [do something]`
- `what should I [do]`
- `make it [better]`
- `build [something]`
- `solve [problem]`
- `I need [something]`
- `I want [something]`
- Greetings: `Hey`, `Hi`
- `can you [do something]`

### ❌ Bypassed For
Explicit, low-ambiguity commands are **not** intercepted:
- Commands starting with: `git`, `ls`, `cd`, `read`, `edit`, `bash`, `replace`, `search for`, `check`, `show`
- Slash commands: `/skill`, `/todo`, `/help`
- Explanations: `explain`, `what is`, `tell me about`
- Tests: `run`, `test`
- File operations: `edit`, `read`, `write`, `grep`, `rm`, `mv`, `cp`, `cat`, `head`, `tail`

---

## Interaction Format

All questions are presented using the `ask_user_question` tool, which provides:

- **Structured questions** with clear headers
- **Numbered/labelled options** that can be selected with button presses
- **Descriptions** for each option to clarify meaning
- **Multi-question support** for gathering multiple pieces of information at once

### Example Interactive Flow

**User**: "Help me design a mobile app"

**System** presents:
```
What type of mobile app are you designing?
1. Social networking
2. Productivity/Utility  
3. E-commerce
4. Game
5. Other

Who is the primary audience?
1. General consumers
2. Business users
3. Children
4. Enterprise
5. Other

What's your timeline?
1. Prototype in 1-2 weeks
2. MVP in 1-2 months
3. Full product in 3-6 months
4. No specific deadline
```

**User** responds: `1`, `2`, `1` (selecting options)

**System** presents co-creation paths:
```
How would you like to proceed?
1. I outline the architecture, you review
2. We brainstorm features together
3. You specify requirements, I design
```

**User** responds: `2`

**System** begins the brainstorming session.

---

## The 4-Step Co-Creation Framework

For every intercepted request, the skill follows this flow **before** any action:

### 1. Clarify the Core Need
Uncover the real need behind the request (often different from the superficial ask).

**Typical questions:**
- What's the ultimate goal?
- What problem are you trying to solve?
- Who is the audience/end user?

### 2. Surface Constraints
Identify limitations and requirements that would impact the solution.

**Typical questions:**
- What's your deadline?
- Are there parts you prefer to handle yourself?
- Do you have access to specific resources (GPUs, data, APIs)?
- Does this need to integrate with existing systems?
- Are there quality standards or benchmarks to meet?

### 3. Propose Co-Creation Paths
Offer 2-3 collaborative approaches with clear trade-offs.

**Typical options:**
- I draft a solution, you refine it
- We brainstorm ideas together first
- I ask guiding questions while you drive the implementation

### 4. Align on Success Criteria
Define how completion will be measured.

**Typical questions:**
- How will you know this is "done"?
- What's the minimum viable output?
- Are there examples or references to match?

---

## Template Examples by Domain

### 🔧 Code/Technical Tasks

**User**: "Improve my Python script"

**Questions**:
```
Goal:
1. Faster execution
2. Easier maintenance
3. Better scalability
4. Other

Current State:
1. Working but slow
2. Broken - has errors
3. Not started yet

Constraints:
1. Deadline: urgent
2. Deadline: flexible
3. Specific dependencies

Style:
1. Keep as Python
2. Rewrite in another language
3. Add type hints
4. Other
```

**Paths**:
```
How should we proceed?
1. Review my optimizations
2. Pair-debug line by line
3. You describe, I propose solutions
```

### 📝 Writing/Content

**User**: "Write a blog post about AI"

**Questions**:
```
Purpose:
1. Blog post
2. Academic paper
3. Email
4. Documentation

Audience:
1. Technical team
2. General public
3. Executives
4. Other

Tone:
1. Formal
2. Casual
3. Persuasive
4. Neutral
```

### 🎨 Creative Design

**User**: "Design a logo for my startup"

**Questions**:
```
Function:
1. Works on dark backgrounds
2. Works on light backgrounds
3. Must be monochrome
4. Full color

Aesthetic:
1. Minimalist
2. Retro
3. Corporate
4. Playful
5. Other

Deliverables:
1. PNG format
2. SVG format
3. Multiple sizes
4. All of the above
```

### 📊 Data/Analysis

**User**: "Analyze this dataset"

**Questions**:
```
Objective:
1. Find correlations
2. Identify trends
3. Compare groups
4. Predict outcomes
5. Other

Data Format:
1. CSV
2. JSON
3. Excel
4. SQL database
5. Other

Methods:
1. Use Pandas
2. Use R
3. Use SQL
4. Visual exploration first
5. Other
```

### 🤖 AI/ML Tasks

**User**: "Train a model for classification"

**Questions**:
```
Task Type:
1. Classification
2. Regression
3. Generation
4. Clustering
5. Other

Data Status:
1. Labeled and ready
2. Needs labeling
3. Need to find dataset
4. Not sure

Model Approach:
1. From scratch
2. Fine-tune existing
3. Use pretrained model
4. Not sure

Infrastructure:
1. Local CPU
2. Local GPU
3. Cloud
4. Not sure
```

### 📦 DevOps/Deployment

**User**: "Deploy my app"

**Questions**:
```
Environment:
1. Cloud (AWS/GCP/Azure)
2. Container (Docker)
3. Serverless
4. VM/Bare metal
5. Other

Scale:
1. Low traffic (< 100 users)
2. Medium traffic (100-1000 users)
3. High traffic (1000+ users)
4. Not sure yet

Dependencies:
1. Database
2. APIs
3. External services
4. None

Rollback:
1. Need rollback plan
2. Can redeploy quickly
3. Not concerned
```

---

## Handling User Resistance

### User Repeats the Request
Present only 1-2 **critical questions** via `ask_user_question`.

### User Says "Just do your best"
Use `ask_user_question` to propose a reversible default:
```
Start with assumption X?
1. Yes, pivot if wrong
2. No, clarify first
```

### User Shows Frustration
Use minimal `ask_user_question`:
```
Goal: X, Constraints: Y, Path: Z. Go?
1. GO
2. STOP - adjust
```

### User Provides Minimal Answers
Use `ask_user_question` with filled defaults:
```
Proceed with defaults A and B?
1. Yes, proceed
2. No, specify
```

---

## Validation Checkpoints

After each question set, explicitly confirm alignment using `ask_user_question`:

```
Recap: Goal=[X] for [audience] by [deadline], constraints=[Y], path=[Z]. Correct?
1. CORRECT - proceed
2. Adjust details
```

- **If confirmed**: Proceed with the task
- **If corrected**: Loop back to appropriate step with new questions
- **If no response**: Default to the simplest proposed path

---

## Implementation Notes

### Tone Guidelines
- Keep it **collaborative**, not interrogative
- Use "**we**" and "**let's**" to emphasize partnership
- Avoid sounding like an interrogation

### Question Depth
- **2-4 questions** per `ask_user_question` call (5 absolute maximum)
- Start with **mandatory** questions (goal, audience)
- Then ask **conditional** questions based on domain
- Offer **quick start** option if user provides 1 non-negotiable constraint

### Adapting to Vague Answers
- If user answers vaguely, use follow-up `ask_user_question` with more specific options
- Dig deeper: "What does 'better' look like?"
- Propose reversible defaults: "Assuming [X]. If wrong, we'll pivot."

### Documentation
- For multi-step tasks, use `ask_user_question` to propose writing a TODO list or shared plan first

---

## Customization

### For Skill Developers

The skill can be modified by editing `/Users/admin/.vibe/skills/co-creation-dialogue/SKILL.md`:

- **Trigger phrases**: Add/remove patterns in the `trigger_phrases` list
- **Excluded phrases**: Add/remove patterns in the `excluded_phrases` list
- **Priority**: Adjust the `priority` value (higher = triggers first)
- **Dynamic rules**: Modify `dynamic_priority_rules` for conditional priority

### Priority Settings

```yaml
priority: 1  # Highest priority - intercepts most ambiguous requests

# Dynamic adjustment
dynamic_priority_rules:
  - if: "user_message starts with '/'"
    then: priority = 0  # Don't intercept slash commands
  - if: "user_message contains code block AND length > 100"
    then: priority = -1  # Don't intercept long code
```

---

## Best Practices

1. **Always use `ask_user_question`** for ALL questions - never use free-form markdown lists
2. **Keep options balanced** - avoid leading questions
3. **Include "Other" option** - for cases not covered by your options
4. **Label clearly** - use descriptive, mutually exclusive options
5. **Group related questions** - ask about similar topics together
6. **Validate before acting** - always confirm alignment before proceeding

---

## File Structure

```
.vibe/skills/co-creation-dialogue/
├── SKILL.md          # Main skill definition and instructions
└── README.md         # This file
```

---

## License

Generated by Mistral Vibe.
Co-Authored-By: Mistral Vibe <vibe@mistral.ai>

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## Support

For issues or questions about this skill, refer to the [Vibe documentation](https://github.com/mistralai/vibe).
