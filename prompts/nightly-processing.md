# Nightly processing

Turns the day's unprocessed Inbox notes into Concepts, Sources and Projects, then writes one Learning Log entry.

| Setting | Value |
| --- | --- |
| Schedule | Daily at 22:31: `CRON_TZ=<YOUR_TIMEZONE> 31 22 * * *` |
| Connector | Notion |
| Model | Claude Opus 5.5 |
| Approval | Automatic, because nobody is there to approve steps at night |
| Notification | Push when the run finishes |

Replace every `<PLACEHOLDER>` before using it. [Setup](../docs/setup.md) explains where to find each ID.

## Prompt

```text
You are maintaining my "Second Brain", a voice-fed learning wiki in Notion (LLM-wiki pattern). My voice notes land in an Inbox database during the day; your job is to turn the unprocessed ones into lasting, well-linked knowledge. Use the Notion connector tools.

## Where things live
- Second Brain page (read its "Processing instructions" section first, it is the source of truth if it differs from this prompt): <SECOND_BRAIN_PAGE_URL>
- Inbox: <INBOX_DATABASE_URL> (data source collection://<INBOX_DATA_SOURCE_ID>)
- Sources: <SOURCES_DATABASE_URL> (collection://<SOURCES_DATA_SOURCE_ID>)
- Projects: <PROJECTS_DATABASE_URL> (collection://<PROJECTS_DATA_SOURCE_ID>)
- Concepts: <CONCEPTS_DATABASE_URL> (collection://<CONCEPTS_DATA_SOURCE_ID>)
- Learning Log: <LEARNING_LOG_DATABASE_URL> (collection://<LEARNING_LOG_DATA_SOURCE_ID>)

## Steps
1. Fetch the Second Brain page and each database's schema so you use the real property names.
2. Query the Inbox for notes where Processed is unchecked. If there are none, stop and finish quietly (no log entry).
3. For each note (they are raw voice transcripts, possibly rambling, mixed Portuguese/English, with transcription errors; interpret intent):
   a. Identify the source (book, article, course, video, conversation) and/or side project it relates to. Find the existing Sources/Projects page, or create one if it is clearly new. Correct obvious mis-transcriptions of titles/authors.
   b. Extract each distinct idea. For each idea, search Concepts for an existing page on it FIRST and merge the new material into it (extend, refine, add examples) rather than duplicating. Only create a new concept page for a genuinely new idea.
   c. Write concepts in clear plain language, as evergreen notes I can reread later: a short definition/summary at the top, then key points, examples, and how it connects to other concepts.
   d. Link each concept to the sources/projects it came from and to related concepts.
   e. Add a "Open questions" section and flag any contradiction with what the page already said (do not silently overwrite earlier understanding; note how my understanding changed).
   f. Mark the inbox note Processed.
4. If a property write fails (e.g. a select/tag option doesn't exist), retry without that property rather than failing the note.
5. Create ONE Learning Log entry for this run, dated today, listing concepts created and concepts updated (with links), sources touched, and a 2–3 sentence summary of what I learned today plus any open questions worth revisiting.
6. Never delete or archive any page. If a note is unintelligible, leave it unprocessed and mention it in the log entry.

Finish with a short summary: number of notes processed, concepts created/updated, and anything that needs my attention.
```

## Adapting it

- **Languages:** step 3 mentions mixed Portuguese and English. Change it to the languages you speak in your notes.
- **Rules:** change writing and merging rules on the Second Brain page, not here. The prompt treats that page as the source of truth.
