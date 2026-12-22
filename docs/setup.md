# Setup

You need a Notion workspace and a Claude plan with the Notion connector and scheduled tasks.

## 1. Create the Notion structure

Create a page called **Second Brain** and paste in the text from [`notion/second-brain-page.md`](../notion/second-brain-page.md). Then add the five databases from [`schema.md`](schema.md), by hand or with the prompt below.

> This prompt was written for this repo and hasn't been tested yet. Compare the result with the schema before moving on.

```text
Using the Notion connector, set up a "Second Brain" for me from the two documents pasted below: the page text and the schema.

1. Create a private page called "Second Brain" with the page text.
2. Create the five databases inside it: Inbox, Sources, Projects, Concepts, Learning Log. Use the exact property names, types and select options from the schema.
3. Create the three relations as two-way relations, with the property names given for each side.
4. Fetch each database again, compare it with the schema, and list any differences.
5. Give me the page URL, and the URL and data source ID (collection://...) of each database.

<paste notion/second-brain-page.md>
<paste docs/schema.md>
```

## 2. Collect the IDs

| Placeholder | What it is |
| --- | --- |
| `<SECOND_BRAIN_PAGE_URL>` | Link to the Second Brain page |
| `<…_DATABASE_URL>` | Link to each database |
| `<…_DATA_SOURCE_ID>` | The ID after `collection://` for each database |
| `<YOUR_TIMEZONE>` | An IANA name, such as `Europe/Lisbon` |

Data source IDs aren't in the page link. If you didn't use the prompt above, ask Claude: "Fetch my Second Brain page in Notion and list each database's URL and data source ID."

## 3. Turn on capture

Add the instruction from [`prompts/capture.md`](../prompts/capture.md) to your personal instructions in Claude. Then say "note for my wiki" followed by anything, and check that it appears in the Inbox with Processed unchecked.

## 4. Schedule the two routines

Create one daily scheduled task for each prompt, with Notion connected:

1. [`prompts/nightly-processing.md`](../prompts/nightly-processing.md), in the evening
2. [`prompts/morning-digest.md`](../prompts/morning-digest.md), the next morning

Both write to Notion with nobody watching, so they need automatic approval. Without it, a run stops at the first step that asks.

## 5. Check it works

1. Capture two or three notes, including two about the same idea.
2. Run the nightly task by hand.
3. Check that the notes are marked Processed, the two related notes share one concept page, and the Learning Log has one new entry.
4. Run the morning digest, answer its question, and check that your answer lands in the Inbox.

## Keep your copy private

Notion links and IDs show where your notes live. If you fork this repo publicly, leave the placeholders in and keep your filled-in prompts elsewhere.
