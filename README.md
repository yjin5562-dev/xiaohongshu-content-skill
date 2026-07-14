# xiaohongshu-content-skill

`xiaohongshu-content-skill` helps turn real project work and AI workflows into Xiaohongshu posts.

## What It Is

It provides topic selection, hook design, carousel structure, caption writing, publishing checklist, and review templates.

## Use Cases

- Turn a project update into a post.
- Convert a workflow failure into a useful note.
- Build a weekly content queue.
- Review published posts without exposing private analytics.
- Convert a batch of project records into topic pools, carousel packages, and asset checklists.
- Turn anonymized post metrics into one next content experiment without overfitting.

## Install

```bash
mkdir -p ~/.codex/skills
cp -R xiaohongshu-content-skill ~/.codex/skills/xiaohongshu-content-skill
```

## Usage

```text
Use xiaohongshu-content-skill to turn this AI project progress note into 3 Xiaohongshu topic options and one carousel draft.
```

## Not Public

No real account backend data, private messages, customer data, screenshots, copyrighted viral copy, API keys, or platform credentials are included.

## Batch Output

When planning multiple posts, create a topic pool first, then one production package per selected topic. Each package should include title, cover line, carousel page plan, caption, tags, source notes, redaction notes, and a final asset checklist.

## Performance Review

For performance review, use anonymized or aggregate metrics only. Keep incomplete early signals separate from complete post-level data, record missing fields explicitly, and recommend one next variable to test instead of changing title, visuals, topic, length, and posting time at once.

## Local Private Data

```bash
export XHS_PRIVATE_NOTES=/path/to/private-notes
```

Only summarize private notes; do not commit them.
