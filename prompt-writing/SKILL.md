---
name: prompt-writing
description: Draft, review, or iteratively improve reusable LLM prompts with Usman. Use when the prompt itself is the deliverable or when designing a pilot to refine it.
---

# Prompt writing

Always include **Motivation**, **Definitions**, and **Your Task**, even in short prompts. Keep them brief when the task is simple. Use the following order by default. Omit unused headings and drafting notes from the finished prompt.

## Template

```markdown
# Motivation

What are we trying to accomplish? How will the result be used? Include context that helps the model exercise judgment.

# Definitions

Define the concepts the model needs to apply. Explain what qualifies, what falls outside the scope, and how to distinguish plausible neighboring cases.

# Rationale for Key Design Decisions

Explain choices the model might otherwise interpret differently and why they matter.

# Input Structure

Describe what the model receives, how the parts relate, and what information is available when making each decision.

# Procedure

Break the task into concrete steps. State the question each step should resolve and how its answer informs the next step.

# Output Structure

Specify the expected deliverable, format, and any evidence or justification the reader needs. Give an exact schema when a program will consume the result.

# Examples

Show representative inputs and desired outputs. Include a difficult distinction and briefly explain what determines the answer.

# Your Task

State the action to take on the supplied input and what to return. Keep this concise and introduce no new requirements here.
```

**Rationale for Key Design Decisions**, **Procedure**, and **Examples** are optional. Use a procedure when the order of decisions matters or a workflow improves reliability. Include input and output sections when the format or interpretation needs explanation. For simple tasks, fold those details into **Your Task**.

## Working with Usman

- Start with the intended outcome. If a concept is unsettled, propose a definition and a concrete case where competing definitions give different answers. Settle that distinction before polishing the wording.
- For a substantial new prompt, propose the skeleton first. Work through it one section at a time, giving Usman concise, paste-ready wording to react to. If he asks for a complete draft, provide it in one pass.
- Preserve his framing, terminology, and approved text. Read any comments in the working file. When he asks for a proposal, show it in chat. When he approves a change, apply it to the working prompt without reopening settled decisions.
- Before finalizing, check that the definitions, procedure, examples, and output agree. Remove duplicated instructions. Keep drafting history and pilot notes outside the prompt.

## Piloting and iteration

When a prompt will be used repeatedly or a difficult judgment drives the result, suggest a small pilot before scaling up.

1. Choose a few ordinary cases and deliberately difficult ones. Prefer real inputs where available. Include closely matched cases where changing one detail should change the answer. For open-ended tasks, identify what a good response must accomplish.
2. Record expected outcomes or criteria before comparing versions where feasible. Ask Usman to adjudicate genuinely disputed cases. Keep unresolved cases visible.
3. Save the baseline prompt and outputs. Inspect failures against the original inputs. Determine whether the cause is missing context, an unclear definition, a faulty procedure, an output constraint, or another issue.
4. Make the smallest revision that addresses the underlying problem. Rerun the same cases with the model and settings held fixed. Compare changed answers side by side and check previously successful cases for regressions.
5. If performance claims matter, test the revised prompt on fresh representative inputs. A deliberately difficult development set helps find errors but cannot establish the population error rate.
