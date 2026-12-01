---
name: universal-design-for-learning
description: Applies Universal Design for Learning principles to goals, materials, and assessments with multiple means of engagement, representation, and expression. Use for inclusive course design.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: education
---

# Universal Design for Learning

## Overview

Universal Design for Learning (UDL) is a design framework, not a checklist of accommodations. It assumes learner variability is the norm and builds flexibility into goals, materials, and assessments from the start. The three principles are multiple means of engagement, representation, and action and expression.

UDL does not lower rigor. It removes unnecessary barriers while keeping the same high expectations for every learner.

## When to use

- Designing a new course, unit, or lesson.
- Revising a course with persistent accessibility or engagement problems.
- Planning assessments that allow valid demonstration of learning.
- Supporting a diverse cohort with varied prior knowledge, language, and disabilities.
- Reviewing materials before publication.

Do not use as a substitute for individualized accommodations required by law. Use `iep-accommodation-alignment` for that.

## Workflow

### 1. Clarify the goal and the barrier

State the learning goal and separate the goal from the method. "Write a five-page essay" may be a method; "construct a evidence-based argument" is the goal. Identify barriers in the current design.

| Goal | Fixed | Flexible |
| --- | --- | --- |
| Explain the causes of inflation | The explanation must be accurate | Format, length, language support |
| Analyze a dataset | Correct method and interpretation | Tool, dataset choice, presentation |

### 2. Apply multiple means of engagement

- Offer choice in topic, sequence, or format where the goal allows.
- Connect to authentic problems and learner interests.
- Build in feedback and revision.
- Support self-regulation with planning templates and checkpoints.
- Reduce threats and stereotypes that raise anxiety.

### 3. Apply multiple means of representation

- Provide text, audio, video, and diagrams.
- Highlight essential features and relationships.
- Offer worked examples and non-examples.
- Pre-teach vocabulary and provide glossaries.
- Support decoding with captions, transcripts, and readable fonts.
- Connect to prior knowledge and cultural context.

### 4. Apply multiple means of action and expression

- Allow written, oral, visual, or multimodal demonstrations.
- Provide scaffolds: outlines, sentence starters, checklists, templates.
- Teach the tools explicitly.
- Offer practice with feedback before the graded task.
- Use rubrics that focus on the learning goal, not the format.

### 5. Design for accessibility

Accessibility is the floor, not the ceiling. Check:

- Headings and reading order.
- Alt text for meaningful images.
- Captions and transcripts.
- Contrast and color independence.
- Keyboard navigation.
- Screen-reader-compatible documents.
- Plain language and defined jargon.

```bash
npx @axe-core/cli "file://$PWD/page.html"
```

### 6. Build a UDL planning table

| Component | Barrier | UDL option | Evidence |
| --- | --- | --- | --- |
| Lecture | Long monologue | Recording + transcript + concept map | Accessible notes |
| Assessment | Timed essay only | Essay, oral defense, or structured brief | Rubric applied consistently |
| Practice | One textbook | Worked examples + interactive problems | Attempt data |

### 7. Validate with learners

Pilot the design with a small group, including students with disabilities and multilingual learners. Collect feedback on access and workload. Revise before scaling.

### 8. Iterate

UDL is a cycle. Review engagement, accessibility, and outcome data each term. Keep what works, remove what adds choice without value.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Goal clarity | Goals separate the standard from the method |
| Engagement | At least two evidence-based engagement options |
| Representation | Content available in more than one modality |
| Expression | More than one valid way to demonstrate learning |
| Accessibility | Automated and manual checks pass |
| Rigor | Rubric holds the same standard across options |
| Learner input | Pilot feedback collected and acted on |

## Gotchas

- UDL is not "anything goes." Choice must still demonstrate the goal.
- Adding three formats can triple workload without improving access. Choose purposefully.
- Accessibility is necessary but not sufficient. A readable PDF can still be poorly designed.
- Captions generated automatically need review for accuracy.
- Alt text that repeats the caption adds noise. Describe the function or meaning.
- Choice can overwhelm novices. Scaffold choice with defaults and examples.
- A group option may reduce individual accountability. Assess both process and product.
- UDL does not replace IEP or 504 accommodations. It reduces the need for retrofits.
- A course can be accessible and still exclude learners through cost, schedule, or culture.
- Rubrics often reward format over learning. Check for construct-irrelevant criteria.
- Pilot feedback from confident students can miss quieter barriers.
- UDL is not a one-time redesign. It requires iteration.

## Output contract

```json
{
  "course": "Introduction to Economics",
  "goal": "Explain and apply supply and demand to a real market",
  "udl": {
    "engagement": ["choice of market", "weekly reflection", "revision after feedback"],
    "representation": ["text", "audio summary", "worked graphs", "glossary"],
    "expression": ["written brief", "oral presentation", "annotated graph"]
  },
  "accessibility": {"headings": "pass", "alt_text": "pass", "captions": "pass", "contrast": "pass"},
  "assessment": {"rubric": "same criteria across formats", "moderation": "sample double-scored"},
  "pilot": {"participants": 12, "changes": ["shorter video segments", "added graph alt text"]}
}
```

## Checklist

- [ ] Learning goal separated from method.
- [ ] Barriers identified.
- [ ] Multiple engagement options planned.
- [ ] Multiple representation formats planned.
- [ ] Multiple expression options planned.
- [ ] Accessibility checks pass.
- [ ] Rubric applies the same standard across options.
- [ ] Learners involved in the pilot.
- [ ] Accommodations still available separately.
- [ ] Design reviewed and revised.

## Related skills

- `accessibility-format-conversion` for remediation of existing materials.
- `differentiated-reading-level-adaptation` for leveled texts.
- `iep-accommodation-alignment` for individual legal accommodations.
- `formative-assessment-design` for low-stakes checks.
