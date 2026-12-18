# Morteza Azizi

Personal site and technical blog: [mortezaazizi.com](https://www.mortezaazizi.com/)

Writing about software architecture, distributed systems, .NET, and Azure integration.

Two series are underway:

- **Architecture Through Engineering** — architecture learned by building a RAG system. Seven articles are published. Later parts are still drafts.
- **Microsoft Foundry** — from a prompt agent toward enterprise architecture. The first two articles are published: the agent boundary, and an MCP server. The remaining parts are drafts.

## Content

| Path | Role |
|---|---|
| `content/posts/` | Articles. `draft: true` keeps a part off the site. |
| `content/series/` | Series pages (title + description) |
| `content/categories/` | Category pages, including Foundry |
| `content/about/` | About page |

`tags` are technical topics. `series` is a body of related articles. The series name has to match the series page title.

```yaml
series:
  - Microsoft Foundry

tags:
  - microsoft foundry
  - architecture
  - AI
  - MCP
```

A post with no `series` still renders normally. Optional `description` is used as the listing summary; otherwise Hugo takes the first real sentence.
