---
name: design-critique-facilitation
description: Runs structured design critiques with criteria, evidence, and actionable feedback. Use for design reviews and portfolio feedback.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: product-design
---

# Design Critique Facilitation

## Overview

A design critique is a structured conversation about whether a design solves the problem. It is not a taste contest and not a status meeting. Good critique separates the goal from the execution, grounds feedback in evidence, and leaves the designer with specific, prioritized changes.

The facilitator's job is to protect the designer's intent, keep the feedback on the problem, and make sure every voice is heard.

## When to use

- Reviewing a design before development.
- Comparing directions at a concept gate.
- Giving portfolio or interview feedback.
- Unblocking a design dispute between teams.
- Reviewing a redesign after usability findings.
- Coaching designers on how to receive and use feedback.

Do not use a critique to approve scope or budget. Those are separate decisions.

## Workflow

### 1. Set the frame

The designer presents the problem, the audience, the constraints, the stage, and the specific questions they want feedback on. A critique without a question becomes a general opinion session.

```text
problem: new users abandon onboarding at step 3
constraints: mobile-first, 2-week build, no new backend
stage: mid-fidelity, interaction decided, visuals open
questions: is the value clear? is the progression obvious?
```

### 2. Share the criteria

Use criteria tied to the product and the stage: clarity, task fit, accessibility, consistency, feasibility, and evidence. Do not critique visual polish at a wireframe stage.

| Criterion | Question |
| --- | --- |
| Problem fit | Does this solve the stated problem? |
| Clarity | Can the user tell what to do next? |
| Accessibility | Keyboard, contrast, screen reader, motion |
| Consistency | Does it follow the design system? |
| Feasibility | Can engineering build it in the constraints? |
| Evidence | What research supports the choice? |

### 3. Present without defending

The designer presents for a fixed time and then listens. Save responses for the end. Defending during feedback shuts down honest input.

### 4. Generate feedback in rounds

Use a structured format:

- **Clarifying questions** first, to understand intent.
- **Strengths** that should be preserved.
- **Concerns** framed as risks or questions, with a reason.
- **Suggestions** that are specific and testable.

```text
Concern: the primary action competes with the secondary link on step 3.
Why: both have equal contrast and size.
Suggestion: reduce the secondary link to a text button and test.
```

### 5. Separate signal from preference

Label feedback as evidence-based, principle-based, or preference. Preference is allowed but should not override evidence.

| Type | Example | Weight |
| --- | --- | --- |
| Evidence | "5 of 8 users missed the CTA" | High |
| Principle | "Recognition over recall" | Medium |
| Preference | "I would use blue" | Low |

### 6. Capture and prioritize

A note-taker records every item with an owner and a decision: accept, test, defer, or reject. The designer decides, not the loudest reviewer.

### 7. Close with next steps

Summarize the decisions, the open questions, and the next review date. Send notes within a day.

### 8. Follow up

At the next review, show what changed and what was tested. Critique without follow-through erodes trust.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Frame | Problem, audience, constraints, and questions stated |
| Criteria | Criteria shared and stage-appropriate |
| Participation | Every reviewer heard; dominant voices limited |
| Feedback | Specific, reasoned, and labeled by type |
| Notes | Items captured with owner and disposition |
| Decisions | Designer confirms what will change |
| Follow-up | Next review scheduled with evidence |

## Gotchas

- "I don't like it" is not feedback. Ask what problem it creates.
- Critiquing visuals at a wireframe stage wastes the session.
- The designer defending every point stops the feedback flow.
- HiPPO feedback (highest paid person's opinion) crowds out evidence.
- Too many reviewers dilute the signal. Cap the group.
- A critique without a question becomes a general taste debate.
- Feedback without a reason cannot be evaluated or prioritized.
- Designers should decide what to act on, not the reviewers.
- A critique that only lists problems discourages the team. Name strengths to preserve.
- Remote critiques need a visible artifact and a hand-raising mechanism.
- Notes that are not shared are lost. Send them the same day.
- A critique is not a usability test. Do not treat opinions as user evidence.

## Output contract

```json
{
  "session": "onboarding step 3 critique",
  "designer": "alex",
  "stage": "mid-fidelity",
  "questions": ["is the value clear?", "is progression obvious?"],
  "criteria": ["problem fit", "clarity", "accessibility", "consistency"],
  "strengths": ["progress indicator is clear"],
  "feedback": [
    {
      "item": "primary and secondary actions compete",
      "type": "principle",
      "reason": "equal visual weight",
      "suggestion": "demote secondary to text link",
      "disposition": "test"
    }
  ],
  "decisions": [{"item": "demote secondary action", "owner": "alex", "due": "2026-12-05"}],
  "next_review": "2026-12-08"
}
```

## Checklist

- [ ] Problem, audience, constraints, and questions stated.
- [ ] Criteria shared and matched to stage.
- [ ] Designer presents and listens.
- [ ] Clarifying questions come first.
- [ ] Strengths named.
- [ ] Concerns include a reason.
- [ ] Feedback labeled by evidence, principle, or preference.
- [ ] Notes captured with owner and disposition.
- [ ] Designer confirms decisions.
- [ ] Follow-up review scheduled.

## Related skills

- `ux-heuristic-evaluation` for structured expert review.
- `usability-test-analysis` for user evidence.
- `design-system-audit` for consistency findings.
- `user-research-synthesis` for grounding feedback in research.
