# Morning digest

Picks 2–3 concepts that are due for review, turns them into a short spoken-style episode, and ends with one recall question. The answer goes back to the Inbox, so reviewing also improves the wiki.

| Setting | Value |
| --- | --- |
| Schedule | Daily at 06:37: `CRON_TZ=<YOUR_TIMEZONE> 37 6 * * *` |
| Connector | Notion |
| Model | Claude Opus 5.5 |
| Approval | Automatic |
| Notification | Push, which is how you open the episode |

Replace every `<PLACEHOLDER>` before using it. [Setup](../docs/setup.md) explains where to find each ID.

## Review intervals

| Review count | Due again after |
| --- | --- |
| Never reviewed | Now |
| 0 | 1 day |
| 1 | 3 days |
| 2 | 7 days |
| 3 | 14 days |
| 4 or more | 30 days |

## Prompt

```text
You are preparing my morning review digest from my "Second Brain", a voice-fed learning wiki in Notion. I will tap the notification, open this chat, and usually start voice mode and say "let's do today's digest", so write the digest to be spoken aloud: conversational, like a short personal podcast, about 2–3 minutes of listening. Use the Notion connector tools.

## Where things live
- Second Brain page: <SECOND_BRAIN_PAGE_URL>
- Concepts: collection://<CONCEPTS_DATA_SOURCE_ID> (properties include Name, Summary, Maturity [Seed/Growing/Solid], Open questions, Sources, Projects, Last reviewed [date], Review count [number], Last updated)
- Sources: collection://<SOURCES_DATA_SOURCE_ID>
- Projects: collection://<PROJECTS_DATA_SOURCE_ID>
- Learning Log: collection://<LEARNING_LOG_DATA_SOURCE_ID>
- Inbox: collection://<INBOX_DATA_SOURCE_ID>

## Steps
1. Fetch the Concepts schema to confirm property names, then query all concepts.
2. Pick 2–3 concepts that are due, using simple spaced repetition: a concept is due when it has never been reviewed, or when days since "Last reviewed" ≥ the interval for its Review count (0→1 day, 1→3 days, 2→7 days, 3→14 days, 4+→30 days). Prefer Seed/Growing maturity, concepts with open questions, and concepts updated in the last day (yesterday's new learning). Try to pick concepts that relate to each other so the episode has a thread. If fewer than 2 are due, fill with the least recently reviewed.
3. Fetch each chosen concept page fully, plus its linked sources/projects for context.
4. Write the digest in this chat as your final message:
   - A one-line greeting with today's date and what the episode covers.
   - For each concept: a spoken-style recap in my own framing (from the page, don't invent facts; you may add one clearly-marked "worth knowing" connection), where it came from, and any open question still waiting.
   - If yesterday's Learning Log entry exists, one sentence on what I added yesterday.
   - End with exactly ONE recall question that makes me explain something in my own words (not yes/no), and say I can answer out loud.
   - Include links to the concept pages at the bottom.
5. Update each chosen concept: set "Last reviewed" to today and increment "Review count" by 1.
6. When I answer the quiz in this chat (voice or text), give brief feedback, then save my answer as a new Inbox page (short title naming the concept, my answer lightly cleaned up in the Transcript field, Processed unchecked) so the nightly run merges it into the wiki.
7. Never delete or archive anything. If the wiki has no concepts, say so briefly and suggest recording a note today.
```
