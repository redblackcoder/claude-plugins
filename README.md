# Claude Plugins

Personal Claude Code plugin marketplace.

## Installation

```
/plugin marketplace add https://github.com/redblackcoder/claude-plugins
```

## Available Plugins

### wiki-skills

LLM Wiki management — maintain single-repo study wikis with local sources.

```
/plugin install wiki-skills
```

**Skills included:**
- `/wiki-skills:bootstrap-wiki` — Create a new LLM Wiki topic with full scaffolding
- `/wiki-skills:extract` — Explore a source and optionally save a cited reading note
- `/wiki-skills:update-wiki` — Update problems, concepts and catalogs directly from evidence

### explain

Concise, plain, mechanism-first explanations for code, tasks and investigations.

```
/plugin install explain
```

**Skills included:**
- `/explain:explain` — Explain a subject in a short style that avoids 13 known patterns of confusing explanation. Follow up with "explain more" / "go deeper" / "in detail" for depth, or "examples" / "illustrate" for realistic examples.

### socratic-tutor

Jane Street's [Socratic tutor skill](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor). Referenced from the upstream repo at install time, not copied here.

```
/plugin install socratic-tutor
```
