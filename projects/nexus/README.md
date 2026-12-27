# NEXUS

A personal workspace for developers who want to find the decision behind a task. It brings notes, projects and Git context together and answers questions with links back to indexed sources.

**Single-user alpha** · FastAPI · PostgreSQL / pgvector · SQLite · React · TypeScript · Tauri

![NEXUS overview showing three sample projects and their upcoming tasks](workspace.png)

## From a question to a source

Suppose a release checklist says “verify recovery” and the recovery procedure lives in a separate runbook. A search for the exact release name works well with keywords. A question like “how do I restore a backup?” may use different words from the runbook. NEXUS can combine both rankings.

1. Choose which documents to index in the workspace.
2. Open **Knowledge → Ask** and ask a question within the selected scope.
3. Inspect the sources attached to the answer and check the original document before acting on it.

## Architecture

```mermaid
flowchart LR
    UI[React desktop or browser] --> API[FastAPI]
    API --> S[Scoped search]
    S --> L[Keyword ranking]
    S --> V[Vector ranking]
    L --> F[Rank fusion]
    V --> F
    F --> E[Evidence and citations]
    E --> UI
```

The API runs locally. A single owner controls what enters the index. SQLite keeps local experimentation simple, while PostgreSQL supports vector search with pgvector. Separating retrieval from answer generation makes a missing source easier to diagnose.

## How I check search quality

The first evaluation set contains **14 documents and 17 queries**. Fifteen questions have answers and two deliberately have none. The latter catch cases where a plausible-looking result could mislead the reader.

| Search mode | Recall at 3 | Precision at 3 |
| --- | ---: | ---: |
| Keyword | 0.13 | 0.07 |
| Semantic | 0.33 | 0.13 |
| Hybrid | 0.33 | 0.13 |

These are fixture results from a synthetic 32-concept vector provider. At three results, hybrid search tied semantic search. The exercise verifies how ranking and measurement interact. The small corpus and synthetic vectors limit what we can infer about real-world accuracy. The next comparison needs the same labels, a real embedding model and a larger set of difficult questions.

*Public engineering note by [Fedor Sokolov](https://github.com/Fedodor). The screenshot uses demo data. The application source and personal workspace are private.*
