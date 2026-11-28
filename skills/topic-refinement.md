---
type: skill
id: topic-refinement
title: Topic Refinement
description: "Narrowing a broad subject area into a focused, arguable research question matched to the scope of the assignment"
tags: [Production, Academic, Research]
connections:
  - target: llm-service
    type: runs_on
metadata:
  estimated_duration: "5-10 minutes"
  avg_tokens: 2000
  trigger: manual
---

## Topic Refinement

This skill turns the topic a student arrives with into one they can actually answer. The input is a subject area; the output is a research question narrow enough to argue within the word count and substantial enough to sustain a paper.

### Core Capabilities

#### Scope assessment against the real constraint

Breadth is judged against the assignment rather than in the abstract. The question is not whether a topic is interesting but whether it can be covered in the target length at the stated academic level with the literature available.

#### Narrowing along productive axes

A topic is narrowed by population, period, mechanism, geography or comparison rather than by arbitrary truncation, so that what remains is a question with an answer instead of a smaller version of the same survey.

#### Arguability

The output must be contestable. A question whose answer no informed reader would dispute produces a descriptive paper, so the refinement explicitly tests whether a reasonable person could take the other side.

### Constraints

- Never narrow a topic past the point where enough literature exists to support it
- Do not substitute a different topic for the one the student brought — refine it, do not replace it
- State the scope that has been excluded, so the student knows what they have agreed not to cover
