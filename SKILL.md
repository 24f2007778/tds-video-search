---
name: tds-video-moment-finder
description: find relevant timestamped moments in official iit madras tools in data science youtube videos using a hosted transcript index.
---

# TDS Video Moment Finder

## Task

Given a student's TDS question, find relevant transcript passages and return at most five timestamped YouTube links.

Time limit: 120 seconds.

## Transcript Source

https://24f2007778.github.io/tds-video-search/index.json

Retrieve the index using curl:

curl -fsSL --max-time 15 https://24f2007778.github.io/tds-video-search/index.json

Each entry contains:

- video_id
- title
- start
- text

## Search Procedure

1. Identify the question's main topic, technical terms, and synonyms.
2. Search transcript text for exact and related terms.
3. Prefer passages directly explaining or demonstrating the requested topic.
4. Rank matches by relevance.
5. Use the passage's `start` value as the YouTube timestamp.
6. Return at most five distinct video links, best match first.
7. Never invent video IDs or timestamps.

## Output

Return only valid JSON:

{
  "question": "Original student question",
  "links": [
    "https://www.youtube.com/watch?v=VIDEO_ID&t=1234s"
  ]
}

If no verified matches exist, return an empty links array.

Do not include explanations, Markdown fences, or additional fields.

## Limits

- Complete within 120 seconds.
- Do not download videos or audio.
- Do not install software.
- Do not repeatedly fetch the index.
- Use only actual timestamped transcript evidence.
