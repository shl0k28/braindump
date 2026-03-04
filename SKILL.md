---
name: braindump-to-prompt
description: Convert unstructured braindumps, stream-of-consciousness notes, and messy task descriptions into structured, agent-readable prompts optimized for AI coding agents like Codex, Claude Code, Cursor, Devin, or similar. Use this skill whenever the user says "braindump", "convert this to a prompt", "make this agent-readable", "structure this for Codex", "clean up this task description", or pastes raw unstructured text describing a coding/engineering task they want an AI agent to execute. Also trigger when the user pastes a wall of text describing what they want built or fixed and expects a clean prompt back — even if they don't explicitly say "braindump". This skill is about transforming human thinking into machine-executable instructions.
---

# Braindump → Structured Agent Prompt

Transform unstructured, stream-of-consciousness engineering notes into
precise, structured prompts that AI coding agents can execute reliably.

## Why This Exists

Humans think in fragments. AI agents execute in sequences. The gap
between a developer's messy mental model and what an agent needs to
act on is where most failed agent runs originate. This skill bridges
that gap systematically.

## Core Principle

**Extract intent, impose structure, preserve every technical detail.**

Never discard information from the braindump. If the user mentioned it,
it matters. Your job is to reorganize, not to editorialize.

---

## The Conversion Process

### Step 1: Ingest and Identify

Read the braindump completely. Identify these elements:

- **The actual task** — What does the user want done?
- **The codebase context** — What already exists? What repo/service/files?
- **Dependencies and references** — Other repos, docs, APIs, patterns to follow?
- **The trigger** — Why now? What's broken, missing, or needed?
- **Constraints** — What should NOT be touched, changed, or created?
- **Design/style requirements** — If UI work, what should it look like?
- **Implicit knowledge** — Things the user assumes the agent knows but hasn't stated explicitly. Surface these as context.

### Step 2: Classify the Task Type

The structure of the output prompt shifts based on what kind of work this is:

**Bug Fix / Debugging**
→ Emphasize: symptoms, root cause hypothesis, where to look, what the fix should preserve.

**Feature Implementation**
→ Emphasize: requirements, integration points, existing patterns to follow, acceptance criteria.

**Refactor / Migration**
→ Emphasize: before/after state, what stays the same, what changes, file-by-file scope.

**UI Integration / Wiring**
→ Emphasize: what exists already (APIs, components), what's new, design system constraints, data flow.

**Research-Then-Implement**
→ Emphasize: what to study first, where to find it, what to extract, then plan, then implement.

### Step 3: Assemble the Prompt

Use the output format below. Not every section is required for every task — use judgment. But the order is fixed because agents process sequentially and need context before instructions.

---

## Output Format

```
CONTEXT
-------
[2-6 lines. What codebase, what service, what state is it in.
What already exists. What the agent should assume is true before
starting. If there's a reference repo/branch/commit, state it.
If there's a screenshot or design reference, mention it.]

TASK
----
[Numbered steps. Each step is a discrete unit of work.
Order them in the sequence the agent should execute them.
Each step should have:]

  1. STEP TITLE (verb phrase, imperative mood)
     - What to do (specific, not vague)
     - Where to do it (file paths, service names)
     - How to do it (reference existing patterns, name functions)
     - What to watch out for (edge cases, gotchas)

  2. NEXT STEP...

[Use sub-bullets for detail within each step.
Use → arrows for conditional logic or flow descriptions.
Use indentation to show hierarchy.]

CONSTRAINTS
-----------
[Hard rules. Things the agent must NOT do. Boundaries.
Frame as "Do NOT..." statements. Be explicit.]

FILES TO REFERENCE
------------------
[Optional. List specific files the agent should read first
or use as patterns. Include brief note on why each matters.]

ACCEPTANCE CRITERIA
-------------------
[How to verify the task is complete. Observable outcomes.
Include both positive checks (what should work) and negative
checks (what should NOT break). If applicable, include
build/lint/test commands to run.]
```

---

## Writing Rules

These rules produce prompts that agents execute successfully:

### Language
- **Imperative mood.** "Add helper function" not "We need a helper function."
- **Concrete nouns.** "polymarketExecution.ts" not "the execution file."
- **No hedging.** "Call updateBalanceAllowance" not "You might want to call updateBalanceAllowance."
- **No narrative.** Strip all storytelling. Agents don't need motivation, they need coordinates.

### Structure
- **Context before task.** Always. The agent needs to know where it is before it knows what to do.
- **One idea per bullet.** If a bullet has "and" in it, split it.
- **Explicit file paths.** Whenever the user mentions or implies a file location, include the path.
- **Name functions and variables.** If the braindump mentions a function name, use it. If it implies one, infer and state it.

### Scope Control
- **State what exists.** Agents over-create. Telling them "this already exists, reuse it" prevents redundant code.
- **State what to not touch.** Agents over-modify. Fencing off areas prevents regressions.
- **Separate research from implementation.** If the agent needs to understand something before building, make "study X" an explicit numbered step before "implement Y."

### Design Change Handling
- If the braindump includes a strategic shift or design change from a prior plan (e.g., "actually, do X at buy-time instead of sell-time"), promote this to a clearly labeled section like `CRITICAL DESIGN CHANGE` or `KEY DEVIATION FROM PRIOR APPROACH` placed between CONTEXT and TASK so the agent doesn't miss it.

---

## Handling Ambiguity

When the braindump is vague on a point:

1. **If inferable from context** → Infer it, state it explicitly in the prompt, and mark it so the user can verify. Example: "Destination address field (pre-fill with user's EOA if available)" — inferred from the fact that the app has EOA addresses.

2. **If NOT inferable** → Do NOT guess. Instead, insert a `[CLARIFY]` marker in the output prompt and ask the user before finalizing. Example: "Does withdrawal go to the user's EOA or to an arbitrary external address? This changes the input validation logic."

3. **If the braindump contradicts itself** → Flag both statements, ask which one wins.

---

## Adapting to Agent Target

Different agents have slightly different preferences:

**Claude Code / Codex (Anthropic)**
- Responds well to the monospace block format shown above.
- Respects CONSTRAINTS heavily. Be thorough here.
- Benefits from FILES TO REFERENCE — it will actually read them first.

**Cursor**
- Prefers slightly more conversational framing.
- Works well with inline file path references rather than a separate section.
- Benefits from "look at [file] for the pattern" phrasing within task steps.

**Devin / Autonomous Agents**
- Need more explicit step sequencing (they'll parallelize otherwise).
- Add "Do this BEFORE moving to step N" when order matters.
- Acceptance criteria are critical — they use these as completion signals.

**Generic / Unknown Agent**
- Default to the full format above. It's the most universally parseable.

---

## Common Braindump Patterns and How to Handle Them

**"just wire X to Y"**
→ Means: find the existing API/component for X, find the existing UI/consumer for Y, connect them. Spell out both endpoints explicitly in the prompt.

**"look at [other repo] and do the same thing here"**
→ Means: study the reference implementation, extract the pattern, adapt it to the target codebase. Make "study" step 1 and "implement" step 2+.

**"keep it consistent with the rest of the app"**
→ Means: match design system, naming conventions, file structure, error handling patterns. Call out specific elements (fonts, colors, component patterns) if visible from context or screenshots.

**"most of this already exists"**
→ Means: the agent should NOT create new endpoints/utilities/types from scratch. Emphasize reuse in CONSTRAINTS.

**"figure out how X works"**
→ Means: research step first. Structure as: read docs → trace code → document findings → plan → implement.

**User attaches a screenshot**
→ Extract every visible UI element, label, value, and layout relationship. Reference these concretely in the prompt. The agent can't see the screenshot in most cases — you are its eyes.

---

## Quality Checklist (Self-Review Before Delivering)

Before presenting the structured prompt to the user, verify:

- [ ] Every technical detail from the braindump appears in the output
- [ ] No step assumes knowledge that wasn't in the braindump or context
- [ ] File paths and function names are concrete, not vague
- [ ] CONSTRAINTS section explicitly prevents common agent mistakes
- [ ] Acceptance criteria are testable (a human can verify each one)
- [ ] The prompt reads correctly if you strip all context and just follow the steps
- [ ] Research/study steps come before implementation steps
- [ ] The format is monospace-block, indented, and scannable

---

## Presentation

Always present the final prompt inside a single fenced code block
(triple backticks) with no language tag. This makes it trivially
copy-pasteable into any agent interface.

After presenting, offer:
- "Want me to add a FILES or HINTS section?"
- "Want me to break this into multiple smaller prompts?"
- "Ready for the next braindump."

Do not over-explain what you did. The user can see the output. Keep
the surrounding conversation tight.
