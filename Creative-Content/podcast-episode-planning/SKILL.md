---
name: podcast-episode-planning
description: Plans podcast episodes with audience, narrative arc, interview questions, and production notes. Use for interview shows and narrative series.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: creative-content
---

# Podcast Episode Planning

## Overview

A podcast episode is a story with a beginning, a turn, and a landing. Planning it means knowing who it is for, what they should take away, which stories carry the idea, and where the episode will be recorded and edited.

A list of questions is not a plan. The plan gives the host a route through the conversation and gives the editor the shape of the final cut.

## When to use

- Planning an interview episode.
- Structuring a narrative or documentary episode.
- Preparing a solo commentary or a panel.
- Briefing a guest and a producer.
- Planning a series arc across several episodes.
- Repurposing an episode into clips and a newsletter.

Do not over-script a conversation. The plan is a map, not a transcript.

## Workflow

### 1. Define the audience and the promise

State who the episode is for and what they will be able to do or understand afterward. One promise per episode.

```text
audience: early-career data engineers
promise: understand how to choose between batch and streaming
```

### 2. Choose the format

| Format | Best for | Risk |
| --- | --- | --- |
| Interview | Expertise, stories | Guest rambles |
| Narrative | Investigation, emotion | Production time |
| Panel | Multiple perspectives | Crosstalk |
| Solo | Point of view | Energy management |
| Repurposed live | Community, authenticity | Audio quality |

### 3. Build the narrative arc

Use a simple structure: hook, context, tension, turn, resolution, takeaway. Write one sentence per beat.

```text
hook: the pipeline that looked fine until midnight
context: batch jobs and the promise of simplicity
tension: the data arrived late and the dashboard lied
turn: the team moved one critical path to streaming
resolution: what changed in cost, latency, and on-call
takeaway: choose by freshness need, not fashion
```

### 4. Write the interview questions

Group questions by beat. Start broad, then narrow. Prepare follow-ups for the expected answers, and a few backups.

| Beat | Question | Follow-up |
| --- | --- | --- |
| Context | How did the pipeline work? | What did it cost to run? |
| Tension | When did you notice the delay? | What did you try first? |
| Turn | What made you change? | What almost stopped you? |
| Resolution | What would you do differently? | What should listeners copy? |

Open with a question the guest can answer comfortably. Save the hard or personal question for after trust is established.

### 5. Prepare the guest brief

Send the format, the length, the recording time, the topics, and the technical setup. Ask for pronunciation, title, and links. Tell them whether it is live or edited.

### 6. Plan production

| Item | Detail |
| --- | --- |
| Recording | Remote double-ender or studio |
| Microphones | Dynamic mic, interface, backup track |
| Room | Soft surfaces, no HVAC, wired internet |
| Backup | Local recording per participant |
| Runtime | 35-45 minutes target |
| Music and IDs | Licensed assets, levels |
| Transcript | Human-edited, searchable |

### 7. Plan the edit and the assets

Mark the cold open, the acts, and the outro. List the clips, the show notes, the title options, and the thumbnail. Plan the call to action.

### 8. Publish and measure

Write the title, description, chapters, and transcript. Publish on schedule. Track downloads, completion, and clip performance, and feed the learnings into the next episode.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Audience | Defined with a single promise |
| Arc | Hook, context, tension, turn, resolution, takeaway |
| Questions | Grouped by beat with follow-ups |
| Guest | Brief sent with logistics and topics |
| Audio | Backup recording and room plan |
| Runtime | Planned length fits the format |
| Assets | Transcript, chapters, clips, and notes planned |
| Measurement | Success metrics defined |

## Gotchas

- A famous guest does not fix a missing story.
- Ten questions per beat exhaust the guest and the listener.
- Over-scripting kills spontaneity. Plan beats, not sentences.
- Recording without a local backup risks losing the episode.
- Poor room acoustics cannot be fully fixed in post.
- A cold open that gives away the whole episode removes the reason to listen.
- Guests who have not been briefed often repeat their bio for ten minutes.
- Clips chosen without context can misrepresent the guest.
- Music and sound effects need licensing.
- Transcripts need editing; auto-transcripts mishear names and technical terms.
- A publish date without a promotion plan wastes the episode.
- Downloads are a weak success metric. Completion and action matter more.

## Output contract

```json
{
  "episode": "Batch or stream: choosing by freshness",
  "format": "interview",
  "audience": "early-career data engineers",
  "promise": "choose between batch and streaming using freshness needs",
  "arc": ["hook", "context", "tension", "turn", "resolution", "takeaway"],
  "questions": [
    {"beat": "tension", "question": "When did you notice the delay?", "follow_up": "What did you try first?"}
  ],
  "guest_brief": {"sent": "2026-12-03", "recording": "2026-12-10T15:00:00Z", "platform": "remote double-ender"},
  "production": {"runtime_min": 42, "backup": "local per participant", "transcript": "human-edited"},
  "assets": ["cold open", "3 clips", "chapters", "show notes"],
  "publish": {"date": "2026-12-17", "channel": "main feed"},
  "metrics": ["completion rate", "clicks", "subscriber change"]
}
```

## Checklist

- [ ] Audience and promise defined.
- [ ] Format chosen.
- [ ] Narrative arc written.
- [ ] Questions grouped by beat with follow-ups.
- [ ] Guest brief sent with logistics.
- [ ] Recording and backup plan set.
- [ ] Runtime planned.
- [ ] Edit, clips, and show notes planned.
- [ ] Transcript and chapters prepared.
- [ ] Publish date and metrics set.

## Related skills

- `video-script-storyboarding` for visual adaptations.
- `long-form-content-outlining` for research-backed structure.
- `brand-voice-consistency` for tone and terminology.
- `seo-content-briefing` for discoverability of show notes.
