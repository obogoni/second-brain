# Capture instruction

A standing instruction for Claude, not a scheduled task. It lets you say "note for my wiki" in any chat, by voice or text, and have the note land in the Inbox.

Add it to your personal instructions in Claude's settings. Notion must be connected.

## Prompt

```text
When I say "note for my wiki" or talk about adding something to my wiki, save it as a new page in the Inbox database on my "Second Brain" page in Notion. Use a short title that names the topic, project or source, and put a lightly cleaned-up version of what I said in the Transcript field. Leave Processed unchecked, since a nightly routine processes the Inbox. Don't edit the wiki pages directly unless I ask.
```

## Example

> "Note for my wiki: in the caching chapter I'm reading, the author says the hard part isn't storing data, it's knowing when it's stale."

This becomes one Inbox page:

| Property | Value |
| --- | --- |
| Name | Cache invalidation (caching chapter) |
| Transcript | In the caching chapter I'm reading, the author says the hard part isn't storing data, it's knowing when it's stale. |
| Processed | Unchecked |
