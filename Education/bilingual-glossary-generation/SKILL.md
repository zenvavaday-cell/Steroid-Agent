---
name: bilingual-glossary-generation
description: Builds consistent bilingual terminology glossaries with definitions, context, examples, and provenance. Use for bilingual curricula, translation, and language learning.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: education
---

# Bilingual Glossary Generation

## Overview

A bilingual glossary is a terminology contract. It fixes how a concept is named in each language so that lessons, assessments, subtitles, and translations do not drift. A list of translated words is not enough; each entry needs a definition, a context, an example, and a source.

Build the glossary from the source corpus, not from a generic dictionary. Domain terms often have accepted equivalents that a literal translation would miss.

## When to use

- Building materials for a bilingual or immersion program.
- Translating a course, manual, or assessment.
- Supporting newcomer students in a content class.
- Standardizing terminology across a translation team.
- Creating a learner-facing vocabulary list.

Do not use for legal certification of a translation. A qualified human reviewer must approve high-stakes content.

## Workflow

### 1. Extract candidate terms

Use the source corpus: lesson texts, standards, assessments, and transcripts. Extract noun phrases and repeated domain terms, then rank by frequency and importance.

```python
import re
from collections import Counter

def candidates(text):
    tokens = re.findall(r"[A-Za-z][A-Za-z-]+", text.lower())
    return Counter(tokens).most_common(200)
```

Exclude generic function words. Include acronyms and multiword terms.

### 2. Write a source-language definition

Define the term in plain language for the target learner. Distinguish it from near neighbors.

```text
photosynthesis: the process by which plants use light energy to convert carbon dioxide and water into glucose and oxygen.
```

### 3. Propose target-language equivalents

For each term, collect candidates from authoritative sources, bilingual corpora, textbooks, and subject-matter experts. Record the source and the region.

| Source term | Candidate | Region | Source | Confidence |
| --- | --- | --- | --- | --- |
| photosynthesis | fotosíntesis | Neutral | Textbook | High |
| scaffold | andamiaje | Neutral | Pedagogy glossary | Medium |
| rubric | rúbrica | Neutral | Assessment guide | High |

### 4. Disambiguate polysemy

A term may have different equivalents by context. Record the sense, not just the word.

```json
{
  "term": "scale",
  "senses": [
    {"sense": "measurement instrument", "target": "báscula", "example": "The scale reads 5 kg."},
    {"sense": "range or size", "target": "escala", "example": "The scale of the experiment."}
  ]
}
```

### 5. Add context and examples

Each entry should include:

- Part of speech.
- Definition in both languages.
- One example in the source language and its translation.
- Related terms and antonyms.
- A note on register or regional variation.
- The source and reviewer.

### 6. Review with a bilingual expert

A subject-matter expert checks accuracy. A language expert checks naturalness, register, and regional suitability. A learner representative checks comprehensibility. Record the review date and any disagreements.

### 7. Publish and version

Use a table or JSON file with stable IDs. Include the source corpus version and the glossary version. Publish in the formats learners need: printable PDF, LMS page, flashcards, and screen-reader-friendly HTML.

### 8. Enforce consistency

Run a terminology check on translated materials. Flag variants that are not in the glossary. Update the glossary when a new term is approved, not in a side document.

```bash
rg -n -i 'scaffold|andamiaje|andamio' content/
```

## Validation

| Gate | Pass criteria |
| --- | --- |
| Coverage | All high-frequency domain terms included |
| Definition | Plain-language, accurate, and distinct from neighbors |
| Equivalent | Sourced and reviewed by a bilingual expert |
| Context | Example in both languages |
| Consistency | Translated materials use the approved term |
| Accessibility | Glossary available in accessible formats |
| Provenance | Source and reviewer recorded for each entry |

## Gotchas

- False friends produce confident errors. Check the sense, not the spelling similarity.
- A term may be masculine in one region and feminine in another. Record the variation.
- Acronyms often stay in the source language. Decide and document the rule.
- Literal translation of idioms usually fails. Translate the meaning.
- Machine translation is a candidate generator, not an authority.
- A glossary without examples is hard for learners to use.
- Over-standardizing can make text unnatural. Allow justified exceptions.
- Regional variants matter for immersion programs. Pick one for the main entry and list alternatives.
- Script direction and font support affect layout and accessibility.
- Terms can change with curriculum updates. Version the glossary and review annually.
- Translating assessment items can change difficulty. Review with assessment specialists.
- A glossary that learners cannot find is not used. Link it from every lesson.

## Output contract

```json
{
  "glossary": "Grade 7 Science, English-Spanish",
  "version": "1.2.0",
  "source_corpus": "science-unit-3@2026-11",
  "entries": [
    {
      "id": "SCI-0042",
      "source": "photosynthesis",
      "target": "fotosíntesis",
      "pos": "noun",
      "definition_en": "the process by which plants convert light, water, and carbon dioxide into glucose and oxygen",
      "definition_es": "el proceso por el cual las plantas convierten luz, agua y dióxido de carbono en glucosa y oxígeno",
      "example_en": "Photosynthesis occurs in the chloroplasts.",
      "example_es": "La fotosíntesis ocurre en los cloroplastos.",
      "source_ref": "textbook p. 112",
      "reviewer": "bilingual science specialist",
      "confidence": "high"
    }
  ],
  "checks": {"coverage": "pass", "consistency": "pass", "accessibility": "pass"}
}
```

## Checklist

- [ ] Source corpus defined.
- [ ] Candidate terms extracted and ranked.
- [ ] Source definitions written.
- [ ] Target equivalents sourced.
- [ ] Polysemy and regional variants handled.
- [ ] Examples added in both languages.
- [ ] Bilingual expert review completed.
- [ ] Provenance recorded.
- [ ] Glossary published in accessible formats.
- [ ] Consistency check run on translated materials.

## Related skills

- `differentiated-reading-level-adaptation` for learner-friendly wording.
- `language-proficiency-assessment` for placing learners by proficiency.
- `accessibility-format-conversion` for accessible glossary output.
- `curriculum-grounded-quiz-generation` for consistent assessment language.
