# Schema

Five Notion databases, all on one page called **Second Brain**. Property names matter, because the prompts refer to them.

```mermaid
erDiagram
    CONCEPTS }o--o{ SOURCES : "Sources / Concepts"
    CONCEPTS }o--o{ PROJECTS : "Projects / Concepts"
    CONCEPTS }o--o{ LEARNING_LOG : "Log entries / Concepts touched"
    INBOX
```

The three relations are two-way: each shows up as a property on both databases. The Inbox has no relations.

## Inbox

Raw voice note transcripts waiting to be processed.

| Property | Type | Notes |
| --- | --- | --- |
| Name | Title | Short title naming the topic, project or source |
| Transcript | Text | What was said, lightly cleaned up |
| Processed | Checkbox | Unchecked until the nightly run has handled it |
| Captured | Created time | Automatic |

## Concepts

One page per idea, in my own words. The heart of the wiki.

| Property | Type | Notes |
| --- | --- | --- |
| Name | Title | The idea |
| Summary | Text | Short definition |
| Maturity | Select | `Seed`, `Growing`, `Solid` |
| Tags | Multi-select | No options defined yet |
| Open questions | Text | What is still unclear |
| Sources | Relation → Sources | Where it was learned |
| Projects | Relation → Projects | Where it is used |
| Log entries | Relation → Learning Log | Runs that touched it |
| Last reviewed | Date | Set by the morning digest |
| Review count | Number | Raised by the morning digest |
| Last updated | Last edited time | Automatic |

Links between concepts are page mentions in the body, not a relation property.

### Page layout

The nightly prompt asks for a summary, key points, examples, connections and open questions. In practice, a page looks like this:

```markdown
## In my own words
## Key points
## Example
## Connections
## How my understanding changed
## Open questions
```

"How my understanding changed" holds dated notes, so a corrected idea keeps its history instead of being overwritten.

## Sources

Books, articles, courses and videos I learn from.

| Property | Type | Notes |
| --- | --- | --- |
| Name | Title | |
| Type | Select | `Book`, `Article`, `Course`, `Video`, `Podcast`, `Game`, `Workshop`, `Event` |
| Author | Text | |
| Status | Select | `In progress`, `Done`, `Paused` |
| Link | URL | |
| Summary | Text | |
| Concepts | Relation → Concepts | |

## Projects

Side projects and what I learned from them.

| Property | Type | Notes |
| --- | --- | --- |
| Name | Title | |
| Status | Select | `Idea`, `Active`, `Done` |
| Lessons | Text | |
| Concepts | Relation → Concepts | |

## Learning Log

One entry per processing run: what was learned and which concepts changed.

| Property | Type | Notes |
| --- | --- | --- |
| Name | Title | For example, `2026-01-15 evening run` |
| Date | Date | Day of the run |
| Summary | Text | |
| New concepts | Number | How many were created |
| Concepts touched | Relation → Concepts | Created or updated |

A typical entry has these sections: Notes processed, Concepts created, Concepts updated, Sources touched, What I learned today, Open questions to revisit.
