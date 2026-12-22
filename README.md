# Second Brain

A learning wiki you feed by voice and AI keeps tidy. You talk about what you're reading, building or figuring out. Overnight, Claude turns those notes into linked concept pages in Notion. In the morning, it quizzes you on them.

This repo documents the setup so anyone can try it: the process, the Notion schema and the prompts. It doesn't contain any notes.

## How it works

```mermaid
flowchart LR
    A[Voice or text note] --> B[Inbox]
    B --> C[Nightly processing]
    C --> D[Concepts, Sources, Projects]
    C --> E[Learning Log]
    D --> F[Morning digest]
    E --> F
    F --> G[Recall answer]
    G --> B
```

1. **Capture.** Say "note for my wiki" to Claude and ramble. The note goes to the Inbox, barely edited.
2. **Process, 22:31.** A scheduled task reads the unprocessed notes, pulls out each idea, and merges it into an existing concept page or creates a new one. It links sources and projects, then logs the run.
3. **Review, 06:37.** Another task picks 2–3 concepts that are due and writes a 2–3 minute episode to listen to, ending with one question.
4. **Answer.** Your answer goes back to the Inbox, and that night it refines the concept page.

## Ideas behind it

- **Capturing should take no effort.** Organizing happens later, and not by you.
- **Merge before creating.** One page per idea that grows over time, instead of ten notes saying the same thing.
- **Keep the history.** When your understanding changes, the page records how. Nothing is silently overwritten.
- **Never delete.** The routines can't tidy away something you wanted.
- **Rules live in Notion.** The nightly run follows the instructions on the Second Brain page, so you can change its behavior without touching the scheduled task.

## What's here

| File | What it is |
| --- | --- |
| [`docs/setup.md`](docs/setup.md) | Step-by-step setup |
| [`docs/schema.md`](docs/schema.md) | The five databases and how they connect |
| [`notion/second-brain-page.md`](notion/second-brain-page.md) | Text of the main page, including the processing rules |
| [`prompts/capture.md`](prompts/capture.md) | Instruction for saving notes from any chat |
| [`prompts/nightly-processing.md`](prompts/nightly-processing.md) | Nightly routine |
| [`prompts/morning-digest.md`](prompts/morning-digest.md) | Morning routine |

The prompts are the ones in daily use, with private links and IDs replaced by placeholders.

## Known limits and ideas

- **Searching across many notes.** An agent going through Notion's connector may search less well than one using grep on a local folder. Exporting to Markdown (Obsidian-style) is a possible next step.
- **Reviews count even if you skip them.** The digest updates `Last reviewed` when it's written, not when you listen or answer. Skipped mornings still push concepts further out.
- **Maturity has no definition.** Nothing says when a concept moves from `Seed` to `Growing` to `Solid`, so the model decides.
- **Tags are unused.** The property exists but has no options.

## Contributing

Issues and pull requests are welcome, especially prompt changes. Say what went wrong before, what you changed, and what the next run did differently. Please leave out private notes, Notion links and IDs.
