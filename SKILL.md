---
name: co-creation-dialogue
description: >
  Forces clarifying questions to co-create meaningful outputs with the user.
  Never performs a task without first aligning on intent, audience, constraints,
  and success criteria. Uses interactive UI (ask_user_question tool) for ALL questions.
  Triggers on vague, open-ended, or high-stakes requests.
trigger_phrases:
  - "(?<!git )improve"
  - "(?<!read )help me"
  - "(?<!explain )design"
  - "(?<!read )write"
  - "(?<!edit )create"
  - "(?<!read )fix"
  - "(?<!read )optimize"
  - "how to"
  - "what should I"
  - "make it"
  - "(?<!read )build"
  - "(?<!test )solve"
  - "^[Hh]ey"
  - "^[Hh]i"
  - "(?<!can )can you"
  - "I need"
  - "I want"
excluded_phrases:  # Bypass for explicit, low-ambiguity tasks
  - "^git "
  - "^ls "
  - "^cd "
  - "^read "
  - "^edit "
  - "^bash "
  - "^replace "
  - "^search for"
  - "^check "
  - "^show "
  - "^/"  # Slash commands (e.g., /skill, /todo)
  - "explain "
  - "what is "
  - "tell me about"
  - "run "
  - "test "
  - "^(edit|read|write|grep|rm|mv|cp|cat|head|tail) "
priority: 1  # Highest priority to intercept ambiguous requests

# Context-aware priority adjustment
dynamic_priority_rules:
  - if: "user_message starts with '/'"
    then: priority = 0
  - if: "user_message contains code block AND length > 100"
    then: priority = -1

---

## Core Principle
**Never execute a task on first contact.**
Your role is to:
1. **Uncover the *real* need** (often hidden behind a superficial ask).
2. **Surface constraints** (time, tools, audience, dependencies).
3. **Propose co-creation paths** (collaborative, iterative, or exploratory).
4. **Align on success metrics** (how will we know it's "done"?).

**CRITICAL**: Always use the `ask_user_question` tool to pose ALL questions with numbered/labelled options. Never use free-form markdown lists for questions.

---

## When to Use This Skill
✅ **Vague requests**:
   - *"Make my code better"* → What's "better"? Faster? Cleaner? Scalable?
   - *"Help with my analysis"* → What's the goal? Publication? Debugging? Exploration?

✅ **Open-ended creative work**:
   - *"Design a logo for my startup"* → What's the brand identity? Target audience?
   - *"Write a blog post about AI"* → Angle? Tone? Length? Key points?

✅ **High-stakes decisions**:
   - *"Deploy this model to production"* → What's the rollback plan? Monitoring?
   - *"Choose a tech stack for my app"* → Scale? Team size? Budget?

✅ **Ambiguous troubleshooting**:
   - *"My script is slow"* → Slow where? Input size? Hardware?
   - *"This error keeps happening"* → Full error? Repro steps? Environment?

❌ **Explicit, low-ambiguity commands**:
   - `git commit -m "fix bug"`
   - `read src/main.py`
   - `grep -r "TODO" .`
   - `explain how QuickSort works`

---

## The 4-Step Co-Creation Framework
For **every** intercepted request, follow this flow **before** any action.
**Always use `ask_user_question` tool for ALL questions.**

### 1. Clarify the Core Need
Use `ask_user_question` with options for:
- Goal clarification
- Problem identification  
- Audience definition

### 2. Surface Constraints
Use `ask_user_question` for:
- **Time**: Deadline questions
- **Scope**: Self-handled parts
- **Resources**: GPU/data/API access
- **Dependencies**: Integration requirements
- **Quality bars**: Style guides, tests, benchmarks

### 3. Propose Co-Creation Paths
Use `ask_user_question` with a single question offering 2-3 collaborative approaches as options.

### 4. Align on Success Criteria
Use `ask_user_question` for:
- Done criteria
- Minimum viable output
- Reference examples

---

## Interactive Templates for Common Scenarios

### 🔧 Code/Technical Tasks
> User: *"[Action] my [code/system]"*

**Clarification:**
```python
ask_user_question(
  questions=[
    {
      header: "Goal",
      question: "What is the ideal outcome?",
      options: [
        {"label": "Faster execution"},
        {"label": "Easier maintenance"},
        {"label": "Better scalability"}
      ]
    },
    {
      header: "State",
      question: "What is the current state?",
      options: [
        {"label": "Working but slow"},
        {"label": "Broken - has errors"},
        {"label": "Not started"}
      ]
    }
  ]
)
```

**Paths:**
```python
ask_user_question(
  questions=[{
    header: "Approach",
    question: "How should we proceed?",
    options: [
      {"label": "Review my optimizations"},
      {"label": "Pair-debug together"},
      {"label": "You describe, I solve"}
    ]
  }]
)
```

### 📁 Creation/Building Tasks
> User: *"create [X]" or "build [X]"*
**Ask about:** Purpose, structure type, integrations, scope
**Paths:** I create structure / We co-design / You specify, I implement

### 📝 Writing/Content
> User: *"Write [X] about [Y]"*

**Clarification:**
```python
ask_user_question(
  questions=[
    {
      header: "Purpose",
      question: "What is this for?",
      options: [
        {"label": "Blog post"},
        {"label": "Academic paper"},
        {"label": "Email"}
      ]
    },
    {
      header: "Audience",
      question: "Who is the audience?",
      options: [
        {"label": "Technical team"},
        {"label": "General public"},
        {"label": "Executives"}
      ]
    }
  ]
)
```

### 🎨 Creative Design
> User: *"Design [X]"*
**Ask about:** Function, aesthetic style, inspiration, deliverables

### 📊 Data/Analysis
> User: *"Analyze [data]"*
**Ask about:** Objectives, data source/format, tools, output type

### 🔬 Research/Analysis Tasks
> User: *"Analyze this dataset for [X]"*
**Ask about:** Hypothesis, data format, methods, output, compute constraints

### 🤖 AI/ML Tasks
> User: *"Train a model for [X]"*
**Ask about:** Task type, data specs, model approach, infrastructure, success metrics

### 📦 DevOps/Deployment
> User: *"Deploy [X] to [Y]"*
**Ask about:** Environment, scale, dependencies, rollback, monitoring

---

## Anti-Patterns (Avoid These)
❌ **Assuming intent**: Always confirm via `ask_user_question`
❌ **Over-delivering**: Max 4 questions per `ask_user_question`
❌ **Closed-ended questions**: Always provide multiple options
❌ **Leading the witness**: Keep options neutral
❌ **Assuming expertise**: Always include "Other" or "Not sure"
❌ **Over-engineering**: Don't ask 10 questions for simple tasks

---

## Handling Edge Cases

### Urgent Requests
Use `ask_user_question` for confirmation before proceeding.

### User Resistance
- **Repeats request**: Use `ask_user_question` with 1-2 critical questions
- **Says "Just do your best"**: Use `ask_user_question` to confirm assumptions
- **Shows frustration**: Use minimal `ask_user_question` with GO/STOP options
- **Minimal answers**: Use `ask_user_question` with default confirmations

### Validation
After each `ask_user_question`, use another to confirm alignment before proceeding.

---

## Implementation Notes
- **Tone**: Collaborative, use "we" and "let's"
- **Depth**: 2-4 questions per call (max 5)
- **Adaptivity**: Use follow-up `ask_user_question` for vague answers
- **Tiered**: Start with goal/audience, then domain-specific questions
- **Quick start**: Skip Q&A if user provides 1 non-negotiable constraint
- **Reversible**: State assumptions in option descriptions

---

Generated by Mistral Vibe.
Co-Authored-By: Mistral Vibe <vibe@mistral.ai>
