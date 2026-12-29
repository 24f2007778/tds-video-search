---
name: tds-video-moment-finder
description: find relevant moments in official iit madras tools in data science youtube lectures using a hosted timestamped transcript index. use when students ask where a topic, demonstration, explanation, or tool is discussed in tds videos.
---

# TDS Video Moment Finder

## Objective

Find the most relevant timestamped moments in official IIT Madras Tools in Data Science YouTube videos.

Return valid JSON containing the student's original question and at most five timestamped YouTube links.

Complete the task within 120 seconds.

## Data Source

Use the hosted transcript index:

https://24f2007778.github.io/tds-video-search/index.json

The index contains timestamped transcript passages from official TDS videos.

Do not assume that video titles alone establish where a topic is discussed.

## Step 1: Understand the Question

Read the student's question.

Identify:

- Main technical topic
- Named technologies
- Relevant actions
- Alternative terminology
- Closely related concepts

For example:

Question: Where do they show how to deploy an app to Google Cloud?

Search concepts:

- Google Cloud
- GCP
- deployment
- deploy application
- Cloud Run
- hosting

Keep the search focused on the student's actual question.

## Step 2: Retrieve the Transcript Index

Use curl:

curl -fsSL --max-time 15 https://24f2007778.github.io/tds-video-search/index.json

Retrieve the index only once.

Do not download complete videos.

Do not download unrelated large files.

If retrieval fails, do not invent results.

## Step 3: Find Relevant Transcript Passages

Search the retrieved transcript passages for:

1. Exact topic matches
2. Technical synonyms
3. Relevant demonstrations
4. Closely related explanations

Prioritize passages that directly answer the question.

Prefer transcript evidence over video titles.

Each candidate must have:

- A valid YouTube video ID
- A timestamp in seconds
- Relevant transcript text
- Evidence that the video belongs to the official TDS collection

Do not fabricate missing timestamps or video IDs.

## Step 4: Rank Results

Rank candidates using:

1. Direct relevance to the student's question
2. Explicit mention of the requested technology
3. Evidence of an actual demonstration or explanation
4. Specificity of the transcript passage
5. Accuracy of the timestamp

Prefer the moment where the relevant explanation begins.

Avoid unrelated introductory material.

Avoid duplicate links.

Return no more than five distinct YouTube video links.

## Step 5: Generate Timestamped Links

Use this format:

https://www.youtube.com/watch?v=VIDEO_ID&t=SECONDSs

Use the timestamp from the indexed transcript passage.

Do not invent timestamps.

Do not use timestamps from unrelated videos.

## Step 6: Validate

Before responding:

- Confirm that each video belongs to the official TDS collection.
- Confirm that each result has relevant transcript evidence.
- Confirm that each timestamp is a nonnegative integer.
- Confirm that the links use valid YouTube URLs.
- Remove duplicate video links.
- Keep the best match first.
- Return at most five links.

If no relevant verified passage is available, return an empty links array.

## Step 7: Final Output

Return only valid JSON.

Use exactly this structure:

{
  "question": "The student's original question",
  "links": [
    "https://www.youtube.com/watch?v=VIDEO_ID&t=1234s"
  ]
}

Do not include:

- Markdown fences
- Explanations
- Unsupported claims
- Invented timestamps
- Additional JSON fields

## Execution Limits

- Maximum execution time: 120 seconds
- Maximum available disk space: 100 MB
- Fetch only the necessary transcript index
- Avoid repeated downloads
- Do not download video or audio files
- Do not install additional software
- Do not rely on interactive authentication

## Reliability Principle

Use actual timestamped transcript evidence.

A plausible video title is not sufficient.

Accuracy of the YouTube timestamp is more important than returning five links.

Never fabricate a result to fill the response.
